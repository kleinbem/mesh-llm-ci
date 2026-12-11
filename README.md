# mesh-llm-ci

Run Mesh-LLM's upstream CI lanes (Linux, macOS, Windows) on GitHub-hosted runners for any fork commit, before opening an upstream PR.

Upstream CI ([Mesh-LLM/mesh-llm](https://github.com/Mesh-LLM/mesh-llm)) runs a fork PR only after a maintainer approves it. `check.yml` runs the lanes of upstream's `ci.yml` on any commit instead. Each job uses the checked-out repository's own setup action (toolchain, sccache, linkers) and `just` recipes, so it follows upstream's toolchain and steps without copies here.

## Run

Take the full commit SHA from git or the API, never type it:

```sh
sha=$(gh pr view <N> -R Mesh-LLM/mesh-llm --json headRefOid -q .headRefOid)
gh workflow run check.yml -R kleinbem/mesh-llm-ci -f ref="$sha"
gh run watch -R kleinbem/mesh-llm-ci
```

Inputs:

| Input | Default | Meaning |
|---|---|---|
| `repo` | `kleinbem/mesh-llm` | Repository to check out |
| `ref` | (required) | Full commit SHA, branch or tag |
| `lanes` | `all` | `all` = every `ci.yml` lane; `rust` = Lint and Test only |
| `packages` | (empty) | Cargo packages for the Test rows instead of the whole workspace |
| `filter` | (empty) | Test name filter for the Test rows, e.g. one module's tests |

## Run a script

For checks the fixed lanes can't express (extra environment, a fake fixture, a built binary's output, a race repeated under load), `run.yml` runs a bash script from the checkout root on one platform, with its own toolchain and llama.cpp setup:

```sh
gh workflow run run.yml -R kleinbem/mesh-llm-ci -f repo=kleinbem/mesh-llm -f ref="$sha" -f platform=linux -f script='
mkdir -p "$RUNNER_TEMP/bundle"
MESH_LLM_NATIVE_RUNTIME_BUNDLE_DIR="$RUNNER_TEMP/bundle" cargo test -p mesh-llm-host-runtime --lib native_runtime
'
```

`repo` is the PR's head repository (`kleinbem/mesh-llm` for our PRs); `platform` is `linux` (default), `macos` or `windows`. The script runs with `set -euo pipefail`.

## Clippy diff

Upstreams lint some platforms only (Mesh-LLM: Clippy on Linux; buzz-app: Windows on manual dispatch), so their `main` carries findings there and a plain `-D warnings` run fails every change. `clippy-diff.yml` runs Clippy (warnings, not errors, so every crate compiles) on the base and the head and fails only on findings the head adds, compared without line numbers. It works for any Rust repository:

```sh
gh workflow run clippy-diff.yml -R kleinbem/mesh-llm-ci -f repo=kleinbem/buzz-app \
  -f base="$(git merge-base origin/main HEAD)" -f head="$(git rev-parse HEAD)" -f platform=windows \
  -f packages='Buzz buzz-agent-controller buzz-credential-store buzz-mesh-compute'
```

| Input | Default | |
|---|---|---|
| `repo` | `kleinbem/mesh-llm` | must contain both commits (the fork) |
| `base`, `head` | | full SHAs; `base` an ancestor of `head` |
| `platform` | `windows` | `windows`, `macos` or `linux` |
| `packages` | workspace | the packages upstream's job lints on that platform, plus changed crates outside them; a package missing at the base (a new crate) is skipped there |
| `features` | | e.g. Mesh-LLM on Windows: `mesh-llm-system/dynamic-native-runtime,mesh-llm-skippy-adapter/dynamic-native-runtime` |
| `toolchain` | `repo` | the channel of `rust-toolchain` or `rust-toolchain.toml` (`stable` without either, as Mesh-LLM), or a version |

The job summary lists the new findings, the ones the head fixes, and the head's other findings in files the change touches. Check those by hand: a finding removed and an identical one added in the same file cancel out. A collapsed list of all head findings covers changes (features, macros, shared types) that move findings in untouched files.

## Mutants & Semver

`mutants-semver.yml` runs diff-scoped mutation testing (`cargo mutants --in-diff`) and public API semver checking (`cargo semver-checks check-release --baseline-root`) for any Rust repository:

```sh
gh workflow run mutants-semver.yml -R kleinbem/mesh-llm-ci \
  -f repo=kleinbem/mesh-llm -f base="$(git merge-base origin/main HEAD)" \
  -f head="$(git rev-parse HEAD)" \
  -f packages='mesh-llm-moa-plugin mesh-mixture-of-agents'
```

| Input | Default | Meaning |
|---|---|---|
| `repo` | `kleinbem/mesh-llm` | Repository containing both commits |
| `base`, `head` | (required) | Full SHAs; `base` an ancestor of `head` |
| `mode` | `both` | `both`, `mutants`, or `semver` |
| `packages` | workspace | Space-separated packages (prefer changed crates on large repos) |
| `features` | (empty) | Comma-separated Cargo features |
| `release_type` | `minor` | `minor`, `patch`, or `major` for `cargo-semver-checks` |
| `fail_on_missed` | `false` | Whether surviving or timed-out mutants fail the job (baseline/build errors always fail) |
| `toolchain` | `repo` | the channel of `rust-toolchain` or `rust-toolchain.toml` (`stable` without either, as Mesh-LLM), or an explicit version (e.g. `1.100.1`) |

The `mutants` job writes a caught/missed/timeout summary to the step summary and uploads `mutants.out` as an artifact. The `semver` job checks each selected crate that has a non-proc-macro library target in both `base` and `head`, skipping binary-only, proc-macro, or newly added crates.

## Jobs

The jobs carry upstream's `ci.yml` names: Lint (`just lint`), Test on Linux, macOS and Windows (`just test-rust`), Console (`just test-ui`), Dependency advisories (`just deny`), Public website, Inference smoke (CPU) and CPU host smoke on macOS, Windows and Windows ARM64. Resolve lists `ci.yml`'s jobs in its summary; when that list changes, update `check.yml`.

## Differences from upstream

- Smokes use the pinned Skippy release; a `Skippy-Ref` override from a PR body isn't mirrored.
- No `PR / …` gate jobs; their results are the lanes above.
- `packages` and `filter` narrow the Test rows, which upstream always runs over the whole workspace.
- Inputs reach the shell only through environment variables and are validated in the Resolve job.

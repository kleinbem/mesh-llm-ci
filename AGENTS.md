# mesh-llm-ci

GitHub Actions runner repository for running upstream Mesh-LLM CI lanes, clippy diffs, and mutation/semver checks against fork commits before opening upstream PRs.

## Layout

| Path | Responsibility |
|---|---|
| `.github/workflows/check.yml` | Runs upstream Mesh-LLM Linux/macOS/Windows CI lanes on any commit. |
| `.github/workflows/clippy-diff.yml` | Runs scoped `cargo clippy` checks against changed code. |
| `.github/workflows/mutants-semver.yml` | Mutation testing (`cargo-mutants`) and semver compatibility checks. |
| `.github/workflows/run.yml` | Manual dispatcher workflow. |
| `.github/workflows/fleet-lint.yaml` | Fleet workflow linting (`actionlint`, `zizmor`, `yamllint`, `doc-paths`). |

## Conventions

- Runner workflows (`check.yml`, `clippy-diff.yml`, `mutants-semver.yml`, `run.yml`) are manually dispatched (`workflow_dispatch`), while `fleet-lint.yaml` runs on `push`/`pull_request`; pin all third-party actions by full commit SHA with a version comment.
- Keep top-level `permissions: {}` and grant least-privilege job permissions.
- See `docs/architecture.md` for workflow boundaries and invariants.

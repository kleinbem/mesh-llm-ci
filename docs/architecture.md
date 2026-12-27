# Architecture — mesh-llm-ci

```mermaid
flowchart LR
  Dispatch["workflow_dispatch (repo + ref)"] --> Check[".github/workflows/check.yml"]
  Dispatch --> Clippy[".github/workflows/clippy-diff.yml"]
  Dispatch --> Mutants[".github/workflows/mutants-semver.yml"]
  Dispatch --> Run[".github/workflows/run.yml"]
  PR["Pull Request"] --> Lint[".github/workflows/fleet-lint.yaml"]
```

## Components

| Component | Purpose | Key Files |
|---|---|---|
| Cross-Platform CI Mirror | Executes Mesh-LLM's Linux, macOS, and Windows test lanes on fork commits before upstream maintainer approval. | `.github/workflows/check.yml` |
| Static & Quality Gates | Scoped clippy diff analysis and mutation/semver verification. | `.github/workflows/clippy-diff.yml`, `.github/workflows/mutants-semver.yml` |
| Manual Runner & Lint | Ad-hoc dispatch entry point plus fleet-wide `actionlint`/`zizmor` validation. | `.github/workflows/run.yml`, `.github/workflows/fleet-lint.yaml` |

## Invariants

1. **Pinned actions:** Every `uses:` action reference is pinned to a full 40-character commit SHA.
2. **Least-privilege permissions:** Top-level `permissions: {}` with minimal per-job grants.

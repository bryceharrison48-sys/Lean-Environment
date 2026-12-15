# Lean Environment

Reproducible Lean 4 project with Mathlib for formalizing and verifying proofs.

## Codespaces

Open the repository in a Codespace. The development container installs the
repository's pinned Lean toolchain, resolves dependencies, and downloads the
Mathlib cache automatically.

## Local setup

Install [Elan](https://github.com/leanprover/elan), then run:

```sh
lake exe cache get
lake build
```

Elan reads `lean-toolchain`, so `lean` and `lake` use the same pinned version
locally and in CI.

## Project layout

- `LeanEnvironment.lean` is the library entry point.
- `LeanEnvironment/` contains Lean source modules.
- `docs/PROOF_LEDGER.md` tracks proof and compilation status.

Add new modules under `LeanEnvironment/` and import them from
`LeanEnvironment.lean` when they should be part of the default library build.

## Verification

Run `lake build` before committing. The GitHub Actions workflow also builds the
project, checks that Mathlib's cache is used, and verifies the library entry
point imports every source module.

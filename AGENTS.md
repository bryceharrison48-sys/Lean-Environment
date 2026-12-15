# Universal AI Agent & Lean 4 Formalization Protocol

## 1. Execution & Safety Boundaries
- **Explicit Authorization Only:** Never run background daemons, spawn autonomous sub-agent loops, or modify files outside the explicit scope of the user's prompt.
- **Browser/Container Isolation:** Operate strictly within the active Codespace/container environment.
- **Compiler-Grounded Truth:** No proof is complete until `lake build` or `lake env lean <file>` exits with status `0` and zero `sorry` or `admit` warnings. Always verify changes in the terminal.

## 2. Mathematical & Reasoning Standards
- **Constructive Rigor:** Prioritize constructive logic, explicit algebraic derivations, and exact step-by-step calculations.
- **Axiom & Stochastic Restriction:** Do not introduce unnecessary axioms (`Classical.choice`, custom `axiom` declarations) or probabilistic/statistical arguments unless explicitly requested for a breakthrough implication.
- **Modular Decomposition:** Break complex proofs into small, verifiable `private lemma` blocks before proving the main theorem.
- **Ledger Synchronization:** When a theorem is proven or a new goal is staged, update `docs/PROOF_LEDGER.md` to reflect the exact compilation status.

## 3. Strict Output Formatting
- **Zero-Prose Lean Generation:** When generating, editing, or refactoring `.lean` files, output **only** valid Lean 4 syntax. Omit conversational filler, section labels, and explanatory prose outside standard Lean docstrings (`/-- ... -/`).
- **Deterministic Tactics:** Prefer explicit `rw`, `calc`, `exact`, `apply`, and `simp only [...]` over broad, opaque automation (`simp`, `aesop`) to ensure fast compilation and clear logical steps.

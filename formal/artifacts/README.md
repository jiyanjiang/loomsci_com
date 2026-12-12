# LoomSci Formal Lean artifact

Version: `v0.10.0`

This archive contains the Lean source needed to inspect the current formal
statements and proofs. It does not contain the Mathlib cache or `.lake`
artifacts.

Build from the archive root:

```bash
cd lean
lake build
```

Axiom audit target:

```text
propext
Classical.choice
Quot.sound
```

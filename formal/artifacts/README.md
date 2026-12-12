# LoomSci Formal artifacts

Version: `v0.23.0`

Two archives are published:

- `loomsciformal-lean-v0.23.0.tar.gz` — Lean source and formal
  statement/proof material. It does not contain the Mathlib cache or `.lake`
  artifacts.
- `loomsciformal-numerics-v0.23.0.tar.gz` — numerical schemas,
  `library` records, executable numerical code, and run outputs.

Canonical downloads are GitHub Release assets:

https://github.com/jiyanjiang/loomsciformal/releases/tag/v0.23.0


Build the Lean archive from its root:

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

Run the numerical archive from its root:

```bash
python3 -m venv .venv
.venv/bin/pip install -r numerics/requirements.txt
PYTHON=.venv/bin/python scripts/verify_numerics.sh
```

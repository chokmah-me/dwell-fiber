# AGENTS.md — dwell-fiber

## What this is
Formally-verified ransomware defense: eBPF dwell-time tracking with ADMM economic enforcement (throttle/kill), plus rate-based WIP detection for fast intermittent encryption. Coq proofs: 76/76, zero admitted.

Full agent guidance for this repo lives in `CLAUDE.md`; this file is the cross-tool summary. Read `CLAUDE.md` before substantive work.

## Layout (top level)
- `BENCHMARKS.md`
- `CHANGELOG.md`
- `CITATION.bibtex`
- `CITATION.cff`
- `CLAUDE.md`
- `CONTRIBUTING.md`
- `COQ_INSTALLATION.md`
- `LICENSE`
- `Makefile`
- `README.md`

## Work rules
- Measurement runs require a BPF-capable host; simulation-mode numbers are not measurements and must never be reported as such.
- Go daemon + eBPF (clang) + Coq/Lean proofs; keep the three layers' claims separate.

## Canonical docs
- `README.md` — purpose, usage, and status.
- `CITATION.cff` — how to cite the associated paper/record.
- `LICENSE` — terms of use.

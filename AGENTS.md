# AGENTS.md — dwell-fiber

Formally-verified ransomware defense: eBPF dwell-time tracking, ADMM economic enforcement (throttle/kill), plus Coq proofs. Three layers: kernel (eBPF), userspace (Go), proofs (Coq).

## Commands

```bash
make            # bpf + coq + daemon (daemon needs the BPF object first)
make bpf
make test       # Go unit tests; no BPF/root
make verify     # Coq + coqchk
make run        # needs root; observation mode unless --enable-enforcement
```

Platform: Ubuntu 25.10+, kernel 5.8+, Go 1.24, clang-20. Before first BPF build:

```bash
sudo ln -sf /usr/include/x86_64-linux-gnu/asm /usr/include/asm
```

## Work rules

- Measurement runs require a BPF-capable host. Simulation-mode numbers are not measurements; never report them as such.
- Keep Go / eBPF / Coq claims separate.
- BPF object must exist before `make daemon` (not embedded).
- Enforcement is off by default. Alpha in proofs: `0 < α < 2`.

## Pointers

- `README.md` — purpose and status
- `CLAUDE.md` — architecture, Ubuntu gotcha, test notes
- `Makefile` — live target list

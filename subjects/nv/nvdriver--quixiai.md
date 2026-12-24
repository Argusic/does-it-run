# nvdriver

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/QuixiAI/nvdriver, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/run/6e872506-ea24-425e-abe3-d9844edb7de2

## Pinned environment

- Project commit: `ef8fdf9c754e31abb809f5f0a295c3cdffa5f630`
- Test commit: `ef8fdf9c754e31abb809f5f0a295c3cdffa5f630`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 3 to 9.4 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 9.4 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6e872506-ea24-425e-abe3-d9844edb7de2) |
| 2 | pass with mocks | 92 | 9 | 6.1 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d8d0b0f8-b307-4fcf-b153-d9d2bf458140) |
| 3 | pass with mocks | 92 | 11.2 | 3 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0c2203c7-e5dd-4e0e-a312-bd77041f278e) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No Rust toolchain installed (rustc/cargo)`
- 1 min: `/sbin/modprobe not found (kmod package missing)`

Attempt 2:

- 5 min: `Kernel module C shim linking failed: /lib/modules/6.8.0-149-generic/build missing (no root in container)`
- `test_symbol_conformance.py: 2 errors - /sbin/modprobe not found`
- `test_gate_cases.py: 1 skipped - modinfo not in standard admin directory`

Attempt 3:

- `make modules: kernel headers missing at /lib/modules/6.8.0-147-generic/build , cannot compile the C kernel shim into nvidia_rs.ko`
- `test_symbol_conformance.py: /sbin/modprobe not found in container , 2 tests fail with FileNotFoundError`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# nvdriver/nvdriver

**Verdict: runs.** Argusic Score 88 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nvdriver/nvdriver, licensed NOASSERTION, written in Rust.

Evidence and recordings: https://argusic.com/subject/nvdriver-nvdriver

## Pinned environment

- Project commit: `e51e0ac86e30fc6e505c94d7a06e5f09abe620f1`
- Test commit: `e51e0ac86e30fc6e505c94d7a06e5f09abe620f1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 8.5 to 10.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7 | 8.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5984fb20-844e-4b99-bf3b-21b886a5aee8) |
| 2 | pass | 100 | 1.5 | 10.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/45d2c0ca-297e-4edd-a29d-c74923765f4d) |
| 3 | pass with mocks | 72 | 7 | 8.5 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f24a1240-41df-43b4-9ad9-20a251e65d34) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `tests/kernel-module-gate/test_symbol_conformance.py: 2 tests failed with FileNotFoundError because /sbin/modprobe does not exist in this container`

Attempt 2:

- `Kernel module build fails: no /lib/modules/$(uname -r)/build -- kernel headers not installed in container`
- `Guest build (QEMU test VM) fails as transitive dependency of kernel module build`
- 3 min: `test_symbol_conformance.py: 2 tests required /sbin/modprobe which does not exist in container`

Attempt 3:

- `kernel module build fails: /lib/modules/6.8.0-147-generic/build (kernel headers) not found in container`
- `test_symbol_conformance fails: /sbin/modprobe not found (kmod package not installed in container)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

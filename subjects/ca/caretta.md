# caretta

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/groundcover-com/caretta, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/caretta

## Pinned environment

- Project commit: `280d1640ce0174b1dfdd7d05bdd104604aa04508`
- Test commit: `280d1640ce0174b1dfdd7d05bdd104604aa04508`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 3.7 to 5.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3 | 3.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/fa3ec1ef-3644-4846-8c9f-a5ec9bf8b24f) |
| 2 | pass | 100 | 7 | 5.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/74f0fabb-f61b-4693-80c1-ecf3e2003462) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Missing bpf2go-generated types (bpfObjects, bpfPrograms, bpfMaps, loadBpfObjects) needed by pkg/tracing/probes.go. eBPF C code cannot be compiled without clang-14 and bpf2go which are not installed.`
- 1 min: `Go 1.21.13 not found in the container; project requires Go 1.19+.`

Attempt 2:

- 1 min: `go not installed in environment`
- 2 min: `clang-14 not installed, needed to compile eBPF C code`
- 1 min: `libbpf headers not present`
- 1 min: `bpf2go tool not installed`
- 2 min: `generated eBPF Go bindings (bpf_bpfel_x86.go) missing`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

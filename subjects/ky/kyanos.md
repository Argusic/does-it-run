# kyanos

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hengyoush/kyanos, licensed Apache-2.0, written in C.

Evidence and recordings: https://argusic.com/subject/kyanos

## Pinned environment

- Project commit: `801deffdbe7a99dedbced98b441e3258c8bf9444`
- Test commit: `801deffdbe7a99dedbced98b441e3258c8bf9444`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 16.9 to 38 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 31.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/954c7fd0-8dc3-4494-a44a-4d491c0ca2a9) |
| 2 | fail | 20 | n/a | 38 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b307e0c9-3086-499d-a0b7-3d0906ca452c) |
| 3 | pass | 100 | 9.3 | 16.9 | 9 | 9 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/fa54fc67-107b-434c-928b-7e69333cc3c7) |

## What was observed on a clean machine

Attempt 3:

- 0.5 min: `Go not installed in container`
- 2 min: `Clang/LLVM not installed`
- 1 min: `libbpf submodule missing (no BPF headers)`
- 6 min: `BPF .o skeleton files missing (embed fail)`
- 0.5 min: `Go vet errors in agent/metadata, agent/metadata/container, agent/metadata/k8s prevent build`
- `MongoDB TestVerifyHandshakingMessages test failure`
- `SSL uprobe tests fail (TestDetectOpenSsl, TestFindLibSslPath, TestGetOpenSslVersionKey)`
- `common TestBytesToIpv4 test failure`
- `common TestIsGoExecutable test failure`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

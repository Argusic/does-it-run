# dsh-mobile

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/saya-ch/dsh-mobile, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dsh-mobile

## Pinned environment

- Project commit: `07d8a237194c679f9cfd0fa182dc4aca9549b43c`
- Test commit: `07d8a237194c679f9cfd0fa182dc4aca9549b43c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 2.8 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 4.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/35baf105-a59b-4f72-b1ba-5faac4e92b66) |
| 2 | fail | 20 | n/a | 2.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/287f65fe-4562-4d44-b7b6-7998bb6535fb) |

## What was observed on a clean machine

Attempt 1:

- `3 origin-proxy IPv6 tests fail because IPv6 loopback (::1) is not available in this container`
- `cpolar tests flaky under parallel load due to port contention (pass when run in isolation)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

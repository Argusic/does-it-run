# nginx-proxy

**Verdict: could not verify.** Argusic Score 23.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nginx-proxy/nginx-proxy, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/nginx-proxy

## Pinned environment

- Project commit: `d1a44f574eb845f859c7e929d545e96ce8adf564`
- Test commit: `d1a44f574eb845f859c7e929d545e96ce8adf564`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 3; wall time 4.4 to 31.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 23.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b0fca97e-9a2c-4c1e-93c4-2e70fca88cc9) |
| 2 | fail | 20 | n/a | 31.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c1ca79d7-ea55-40f1-872c-94c720cab839) |
| 3 | fail | 30 | 1 | 4.4 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/027d51f3-56c0-4a0c-862e-005d8c03a740) |

## What was observed on a clean machine

Attempt 3:

- 8 min: `Docker daemon is unavailable: dockerd requires root (or user namespaces) to start, neither of which is available in this unprivileged container. The project (nginx-proxy) depends on Docker for building its image, running the application, an`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

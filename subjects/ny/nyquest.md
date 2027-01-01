# nyquest

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bdbai/nyquest, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/nyquest

## Pinned environment

- Project commit: `041ea6f5b379e590932e158d5f39c4cf7689cb4d`
- Test commit: `041ea6f5b379e590932e158d5f39c4cf7689cb4d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.4 to 22 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 3.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8c88cd88-f660-400a-bb58-df78d1ed3066) |
| 2 | pass | 93.33 | 20 | 22 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/c575a864-2d81-48cd-8db3-8d4959afaa2b) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Rust toolchain not installed`
- 5 min: `SSL certificate verification failed (CURLE_SSL_CACERT 60) on HTTPS requests - vendored libcurl from curl-sys lacks CURL_CA_FALLBACK and no CA bundle was set`
- `nyquest-backend-reqwest fails to build: ReqwestBackend doesn't implement BlockingBackend trait`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

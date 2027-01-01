# ky

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sindresorhus/ky, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/ky

## Pinned environment

- Project commit: `0d59458a0a58e1c3d7c6db0ab17ed5c7cd671e47`
- Test commit: `0d59458a0a58e1c3d7c6db0ab17ed5c7cd671e47`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 31.4 to 87.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/919dc6e7-6e8d-4643-8846-d77dda65427c) |
| 2 | timeout | none | n/a | 87.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/10757b0d-2133-4e1e-8f5d-2fc542e31833) |
| 3 | pass | 100 | 3 | 31.4 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/adeb0256-5fa2-469a-9309-e23cabd9db93) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `Node.js v18 too old (needs >=22)`
- 1 min: `Node.js v22.0.0 fetch does not support QUERY method and lacks Response.bytes`
- 5 min: `DOMException from signal.throwIfAborted() rejected by AVA t.throwsAsync (isNativeError returns false)`
- `WebKit browser tests need libgstreamer and other system libraries`
- `10 totalTimeout tests are flaky when run concurrently due to timing`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# second-brain-cloudflare

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rahilp/second-brain-cloudflare, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/second-brain-cloudflare

## Pinned environment

- Project commit: `8a29b7352a62d2b7be9757d8431e5a5f994169ee`
- Test commit: `8a29b7352a62d2b7be9757d8431e5a5f994169ee`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 7.5 to 18.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 7.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e7d684ba-d640-4f0f-a5e2-77d47afe900a) |
| 2 | fail | 20 | n/a | 18.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/82feb3d0-492a-4a4c-a2a1-2b37e7832b0f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Node v18.19.1 too old for wrangler (needs >=22) and vitest (needs >=20)`
- 1 min: `Vectorize and AI Cloudflare bindings are remote-only, so local /health reports vectorize ok:false and POST /capture fails with 'Binding AI needs to be run remotely'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# knolo-core

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/HiveForensics-AI/knolo-core, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/knolo-core

## Pinned environment

- Project commit: `386962ea771253944ed2f33ac99b098270770d76`
- Test commit: `386962ea771253944ed2f33ac99b098270770d76`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 15.6 to 18 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 15.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/46822efb-e46f-4dd8-87ef-87179e137cd8) |
| 2 | pass | 100 | 14 | 18 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/bba7f2a0-8b9c-4ee2-99e8-42ef3ae8ab96) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `npm 9.2.0 does not support 'file:' protocol in overrides, blocking install`
- `Node 18 lacks global crypto.subtle; composition conformance test in conformance/composition/v1/run.mjs fails with ReferenceError`
- 3 min: `CLI test expects '/bin/knolo.mjs', '/bin/registry/', and '/work/core/dist/index.js' at root; not present`
- `CLI kar tests expect '/examples/kar/run.mjs' and '/examples/kar-coverage/run.mjs' at absolute path; examples are at '/work/repo/examples/kar-v6/' and '/work/repo/examples/kar-coverage/'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# union

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/unionlabs/union, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/union

## Pinned environment

- Project commit: `031785bb6dc6b957c624e62bc64c184409c97d7b`
- Test commit: `031785bb6dc6b957c624e62bc64c184409c97d7b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 5.2 to 5.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 5.2 | 1 | 1 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/d24cc7b4-4b1c-49aa-9ad1-bfc0da3d70ef) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Crypto is not defined ReferenceError in Node 18: Utils.ts uses globalThis.crypto instanceof Crypto, but Crypto constructor is not a global in Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

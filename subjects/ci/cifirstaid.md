# CIFirstAid

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zuhairhalawa/CIFirstAid, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/cifirstaid

## Pinned environment

- Project commit: `a10308b25eea001f671b6cd36ba859b05ad99446`
- Test commit: `a10308b25eea001f671b6cd36ba859b05ad99446`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 1.5 to 1.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 1.5 | 1 | 1 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/75f9aa60-4916-4ede-a9ef-3dcf199834ca) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js <20 detected (v18.19.1) but package requires >=20`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# korean-law-mcp

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chrisryugj/korean-law-mcp, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/korean-law-mcp

## Pinned environment

- Project commit: `efbf82ca1bc3a76177dcdd7bade0128336ac11bb`
- Test commit: `efbf82ca1bc3a76177dcdd7bade0128336ac11bb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.5 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/76b01a92-b369-45f3-ba60-47f776acefb2) |
| 2 | pass | 100 | 3 | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6bd835f5-94ed-4f5d-9456-b42acc277b7f) |
| 3 | pass | 100 | 2 | 2.5 | 1 | 1 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/11dff0c7-a824-4acd-8fb8-aeac638560a4) |

## What was observed on a clean machine

Attempt 3:

- 0.5 min: `Node.js v18.19.1 installed but project requires >=20.19.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# cc-lens

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Arindam200/cc-lens, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/cc-lens

## Pinned environment

- Project commit: `db90effa1b4f3452b6660e7ff6896901b1efdc56`
- Test commit: `db90effa1b4f3452b6660e7ff6896901b1efdc56`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.1 to 7.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.1 | 7.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6c7f37ab-7a8a-4a08-85a2-89af8b9b9dfa) |
| 2 | pass | 100 | 2 | 5.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f580ec7b-06ff-4a0f-8fa3-0ec8c78fe88c) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `Default Node.js (v18) too old , project requires Node >=20`

Attempt 2:

- 2 min: `System Node.js is v18.19.1 but project requires Node >=20`
- 2 min: `next start warns about standalone config; standalone server.js exits immediately after Ready when run in background`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

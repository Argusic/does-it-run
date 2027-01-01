# awesome-open-commerce

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sthamann/awesome-open-commerce, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/awesome-open-commerce

## Pinned environment

- Project commit: `29a3f7571a7202cf0b784bcfb4a5fe6ab3350eb8`
- Test commit: `29a3f7571a7202cf0b784bcfb4a5fe6ab3350eb8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 0.6 to 0.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 0.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1ec0a49c-08d2-4d78-9952-ef027036b27f) |
| 2 | pass | 100 | 0.05 | 0.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0b5df64f-9c90-4de5-bace-b9b64d270210) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System Node.js is v18.19.1 but project requires >=22.12 for import with JSON syntax`

Attempt 2:

- 2 min: `Container has Node.js v18.19.1 but project requires >=22.12`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

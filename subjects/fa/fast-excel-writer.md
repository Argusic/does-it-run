# fast-excel-writer

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/aVadim483/fast-excel-writer, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/fast-excel-writer

## Pinned environment

- Project commit: `2b5a6c1c0bee0e35a170419af1165f9d8f2da145`
- Test commit: `2b5a6c1c0bee0e35a170419af1165f9d8f2da145`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 8.1 to 11.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 11.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e5640985-0464-4e85-a935-bd47c2dab911) |
| 2 | pass with mocks | 92 | 28 | 8.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d7353904-533a-4d6c-afc7-3eb29da86805) |

## What was observed on a clean machine

Attempt 2:

- 15 min: `No PHP interpreter found in container`
- 3 min: `No Composer binary found`
- 5 min: `PHP 8.3 extension loading required manual ini config`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

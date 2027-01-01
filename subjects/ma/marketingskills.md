# marketingskills

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/coreyhaines31/marketingskills, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/marketingskills

## Pinned environment

- Project commit: `5e721d73ac85be8ba917d6a9ca9cb5bc98f02b80`
- Test commit: `5e721d73ac85be8ba917d6a9ca9cb5bc98f02b80`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 2.2 to 5.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a4f66d42-566b-41d3-bd1d-c9b230e5903d) |
| 2 | pass with mocks | 92 | 25 | 5.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/006b3c1d-e613-49d8-9655-0a7ecbbbd2da) |
| 3 | pass with mocks | 92 | 0 | 2.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/72ead0e0-58c4-4e99-b65b-d8546d4e809b) |

## What was observed on a clean machine

Attempt 2:

- `ads/SKILL.md is 507 lines (exceeds 500-line recommendation)`

Attempt 3:

- `'npx skills add' (recommended install) requires Node >= 22.20.0, container has Node 18.19.1`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# open-kitty/spec-kitty

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/open-kitty/spec-kitty, licensed EUPL-1.2, written in Python.

Evidence and recordings: https://argusic.com/subject/open-kitty-spec-kitty

## Pinned environment

- Project commit: `d8a5abd6f016a95bcff8c2e25433e396c7841427`
- Test commit: `d8a5abd6f016a95bcff8c2e25433e396c7841427`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 38.2 to 48 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 38.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b7599850-185d-48b6-aa3a-c34e7f849322) |
| 2 | pass with mocks | 92 | 1.2 | 48 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e0926229-b196-49c9-9339-bdf21738da85) |

## What was observed on a clean machine

Attempt 2:

- 1.5 min: `Missing packs/internal/ directory (empty internal pack tree not synced from spec-kitty-open-packs)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

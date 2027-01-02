# vite

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vitejs/vite, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/vite

## Pinned environment

- Project commit: `744c1c3c6a98234674b51a081467c4c17e16337f`
- Test commit: `744c1c3c6a98234674b51a081467c4c17e16337f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 5.8 to 5.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 5.8 | 3 | 3 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/bbd43b78-8edc-4e0c-9d72-6d2a231cff55) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 was installed, but project requires ^20.19.0 || >=22.12.0`
- 1 min: `pnpm was not installed in PATH`
- `A few flaky tests (watch mode closeBundle, optimizer discoverBeforeListen) timeout intermittently`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

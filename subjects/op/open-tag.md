# open-tag

**Verdict: runs.** Argusic Score 57.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fancyboi999/open-tag, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/open-tag

## Pinned environment

- Project commit: `35d8eee6c4074c275422c812481cd46d5b1f87b4`
- Test commit: `35d8eee6c4074c275422c812481cd46d5b1f87b4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 12.5 to 26.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 12.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/38cae46b-40ca-49fd-a357-1c86cd15ffca) |
| 2 | pass | 95 | 26 | 26.8 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4d356292-499f-4ad1-98ea-3f4df3bce761) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js 18 lacks --test-force-exit flag used by CI`
- 2 min: `docs-site requires Node >=20.19 (engine mismatch with v18)`
- 10 min: `No Docker or root access , cannot run docker compose for PostgreSQL/Redis`
- `5 Pi runtime tests fail , experimental runtime not installed, test fixtures don't emit required JSON`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

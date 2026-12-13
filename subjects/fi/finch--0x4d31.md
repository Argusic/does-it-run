# finch

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/0x4D31/finch, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/run/8be68082-f245-41dd-9570-585b2591cb80

## Pinned environment

- Project commit: `db48717b488888ac2bfb614e27558b50fd714464`
- Test commit: `db48717b488888ac2bfb614e27558b50fd714464`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.5 to 25.3 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 30 | 11.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8be68082-f245-41dd-9570-585b2591cb80) |
| 2 | pass | 100 | 25 | 25.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5845e1d7-d016-48f0-9c71-3e4df07fdb4f) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Go 1.24+ not installed on system (no root for apt)`
- 8 min: `TestMapPath/query-no-slash unit test expected wrong value`

Attempt 2:

- 1 min: `Go 1.24+ not pre-installed in container`
- 0.5 min: `GOPATH/GOROOT collision warning`
- 20 min: `Watch/inotify-based tests fail with 'too many open files' due to container seccomp profile limiting inotify instances to ~2 per user`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

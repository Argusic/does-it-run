# metalsmith

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/metalsmith/metalsmith, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/metalsmith

## Pinned environment

- Project commit: `9190ff2b66f4d72c28f417ae4a29146f49af12de`
- Test commit: `9190ff2b66f4d72c28f417ae4a29146f49af12de`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.5 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 3.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bc08cce0-2f61-4e10-a32d-784e87e2881d) |
| 2 | pass | 100 | 0.5 | 4.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/7190b995-d62a-42ec-b74e-c021a46f8e44) |
| 3 | pass | 100 | 0.1 | 2.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1026af82-23dd-4f90-9f78-80fe8a006a70) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Test 'CLI > init > should error when git is not in $PATH' fails because node and git share /usr/bin in this container, so restricting PATH to node's dir never removes git`

Attempt 2:

- `Test 'should error when git is not in $PATH' fails because git and node share /usr/bin, so restricting PATH to nodeExecDir does not hide git`

Attempt 3:

- 1 min: `Test 'should error when git is not in $PATH' failed because nodeExecDir (/usr/bin) also contains git in this container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

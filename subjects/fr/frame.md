# Frame

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kaanozhan/Frame, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/frame

## Pinned environment

- Project commit: `fb4731434b0be3d3115d273983d7f8b6a0851659`
- Test commit: `fb4731434b0be3d3115d273983d7f8b6a0851659`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 12.4 to 16.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.25 | 12.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8a71f5e0-e52a-4d2c-967b-600f2fb3d5f4) |
| 2 | pass with mocks | 92 | 0.2 | 16.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5fd945bd-19b9-42ab-9a35-7ba9a1e4bbbb) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `test/envPath.test.js: loginShell never answers /bin/sh , the test assumed passwd entry would never be /bin/sh, but in this container os.userInfo().shell returns /bin/sh`
- 5 min: `test/structureRead.test.js: 'unknown' freshness test used readDescriptor , on this filesystem with coarse mtime precision, the stat-based check doesn't always detect the rewrite`

Attempt 2:

- 6 min: `test failure: envPath.loginShell() returns /bin/sh (dash symlink) in container where passwd shell is /bin/sh , violates 'Never /bin/sh' contract`
- 4 min: `test failure: structureRead 'artifact changed' test writes same-sized JSON swap; on fast container tmpfs mtime/ctime don't advance between same-sized writes, so sameSignature() passes and freshness returns 'fresh' instead of 'unknown'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

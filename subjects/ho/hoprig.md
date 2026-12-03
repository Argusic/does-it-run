# hoprig

**Verdict: runs.** Argusic Score 88 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/allswebtech/hoprig, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/hoprig

## Pinned environment

- Project commit: `f516d64e9a877d3b4432db6a15ae34ac333e46a5`
- Test commit: `f516d64e9a877d3b4432db6a15ae34ac333e46a5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 83.7 to 83.7 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 88 | 2 | 83.7 | 5 | 2 | [run](https://argusic.com/run/06804dcf-81da-4adf-98e2-49b6fbc2556d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18.19.1 requires upgrade to 24.13.1+`
- 2 min: `test/server/service.test.mjs: en_US.UTF-8 locale not on system, LANG filtered from systemd unit`
- `test/seal.test.mjs: 10 failures , npm 11 allows npm ls -g through trap; ss not installed (stand-in fails); ps stand-in doesn't match; tmux stand-in fails`
- `test/addons/gatewayproc.test.mjs: 3 failures , Node 24 detached-child process groups not recognized by belongsTo`
- `test/pidfiles.test.mjs: 2 failures , same process group root cause as gatewayproc`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

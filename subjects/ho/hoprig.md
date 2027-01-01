# hoprig

**Verdict: runs.** Argusic Score 94 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/allswebtech/hoprig, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/hoprig

## Pinned environment

- Project commit: `f516d64e9a877d3b4432db6a15ae34ac333e46a5`
- Test commit: `f516d64e9a877d3b4432db6a15ae34ac333e46a5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 60.6 to 83.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 88 | 2 | 83.7 | 5 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/06804dcf-81da-4adf-98e2-49b6fbc2556d) |
| 2 | pass | 100 | 0.2 | 60.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/93563cc9-dab2-41d8-86ba-2b37c210abd3) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18.19.1 requires upgrade to 24.13.1+`
- 2 min: `test/server/service.test.mjs: en_US.UTF-8 locale not on system, LANG filtered from systemd unit`
- `test/seal.test.mjs: 10 failures , npm 11 allows npm ls -g through trap; ss not installed (stand-in fails); ps stand-in doesn't match; tmux stand-in fails`
- `test/addons/gatewayproc.test.mjs: 3 failures , Node 24 detached-child process groups not recognized by belongsTo`
- `test/pidfiles.test.mjs: 2 failures , same process group root cause as gatewayproc`

Attempt 2:

- 2 min: `Node.js 18.19.1 installed (requires >=24.13.1)`
- 3 min: `xdg-open not available, crashes hoprig demo process`
- `14 test failures: 8 gateway/service tests fail because systemd is unavailable in Docker container (service management requires systemctl); 3 test/gateway/compat.test.mjs fails because upgrade test expects log file from old version; 1 instal`
- 1 min: `Test suite requires Node >=24.13.1; npm test works with the downloaded Node 24.13.1 binary but runs very slowly (5-10 min for full suite)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

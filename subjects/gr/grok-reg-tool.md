# grok-reg-tool

**Verdict: runs with mocks.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/FengZi1221/grok-reg-tool, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/grok-reg-tool

## Pinned environment

- Project commit: `d609705f536d652169cecec989ec9aaeb3199968`
- Test commit: `d609705f536d652169cecec989ec9aaeb3199968`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 7.5 to 16.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 16.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/1e3c8ec6-2b9e-49bf-90b8-205e925c7a63) |
| 2 | pass with mocks | 88 | 8 | 7.5 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/f3e46f14-db45-43ac-b71d-8e52852797a0) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `python3 -m pip install --user -r register/requirements.txt blocked by PEP 668 (externally-managed-environment)`
- 5 min: `/usr/bin/chromium and /usr/bin/chromium-browser absent, so DrissionPage had no browser to launch`
- 6 min: `Registration round aborted with 'page was refreshed' when the OTP page reloaded between fill and click`
- 2 min: `Local server defaults pythonPath to /usr/local/bin/python3, which does not exist here`

Attempt 2:

- 2 min: `Server crashed with EACCES: permission denied, mkdir '/data' on the first authenticated settings request.`
- 2 min: `/api/run/start spawned '/usr/local/bin/python3' and failed with ENOENT.`
- 2 min: `python3 -m pip install -r register/requirements.txt failed with externally-managed-environment (PEP 668).`
- 2 min: `Registration runner failed with FileNotFoundError because no Chrome/Chromium executable was installed.`
- 3 min: `The live xAI signup round using the mock mailbox stayed on the email step and reported '未找到验证码输入框或确认邮箱按钮' with 0 successes and 1 failure.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

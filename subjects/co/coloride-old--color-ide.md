# Coloride-old

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Color-IDE/Coloride-old, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/0a16432f-3d9a-4a55-af3b-b65431b10c3e

## Pinned environment

- Project commit: `5c7eab5b265e63f0e142070ff95807631ce23819`
- Test commit: `5c7eab5b265e63f0e142070ff95807631ce23819`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.7 to 19.5 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 20 | 19.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0a16432f-3d9a-4a55-af3b-b65431b10c3e) |
| 2 | pass | 100 | 2 | 6.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d5c8595b-8c3b-4a11-ab7e-c85985f59ce2) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Electron SUID sandbox requires root on Linux; launch fails without --no-sandbox`
- `test_local_zsh_loads_user_zshenv_and_its_redirected_rc fails because zsh is not installed on this Linux system`
- `test_create_app_imports_when_unix_pty_modules_are_missing fails in isolation due to asyncssh import chain`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

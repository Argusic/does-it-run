# Backlog.md

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MrLesk/Backlog.md, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/backlog-md

## Pinned environment

- Project commit: `c310b7087c3d8d618520bfe4b9918e1c8bc468c4`
- Test commit: `c310b7087c3d8d618520bfe4b9918e1c8bc468c4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 21.8 to 58 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 58 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c1e7973d-6540-406e-bb23-a4eca794c36e) |
| 2 | pass | 100 | 25 | 31.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a29cf491-9463-4a60-ba83-8843add6aa47) |
| 3 | pass | 100 | 3.2 | 21.8 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f275757f-9ab5-4bb4-9998-f3af53826c43) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `bun not installed`
- 2 min: `ssh-keygen not found - test 'preserves commit.gpgSign' requires it`
- 3 min: `Bun YAML parser rejects tab characters - config test 'reads the config key at column 0' failed`

Attempt 2:

- 2 min: `npm global install EACCES on /usr/local/lib/node_modules (no root in container)`
- 15 min: `test 'preserves commit.gpgSign for selected-path auto-commits' failed: ssh-keygen binary missing in container (no root to install openssh-client)`

Attempt 3:

- 0.8 min: `Bun runtime not installed in environment (no root access for apt or curl|bash install script)`
- 0.5 min: `npm install of project dependencies fails with engine warnings (Node 18 < required Node 20) and missing ip-address package`
- 2 min: `ssh-keygen binary not found (missing openssh-client system package, no root to install)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

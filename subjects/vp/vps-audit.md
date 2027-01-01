# vps-audit

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nuver-labs/vps-audit, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/vps-audit

## Pinned environment

- Project commit: `57c323d46b48026740f0b35b9bad6cd6127c757b`
- Test commit: `57c323d46b48026740f0b35b9bad6cd6127c757b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 2.4 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 2.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6f7a3b67-2446-4cfd-a739-f884ba437060) |
| 2 | fail | 20 | n/a | 2.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/076137ba-f0ae-476b-87d1-e94fa6213d0f) |
| 3 | pass | 100 | 3 | 2.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4cc6de42-d40d-4e58-85e0-82354eeb612d) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Debian version parsing fails on non-numeric /etc/debian_version (e.g. 'trixie/sid')`

Attempt 3:

- 1 min: `Debian version check crashes on Ubuntu - /etc/debian_version contains 'trixie/sid', not a number`
- 0.5 min: `grep on missing /etc/sudoers prints stderr noise`
- 0.5 min: `systemctl list-units prints 'not booted with systemd' stderr in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

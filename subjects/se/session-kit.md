# session-kit

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dob323/session-kit, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/session-kit

## Pinned environment

- Project commit: `3978d9845d6c5a2c2c64c1228c0d9d24c1ea4aff`
- Test commit: `3978d9845d6c5a2c2c64c1228c0d9d24c1ea4aff`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 55.2 to 55.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 55.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/26b5f94f-ee67-4db1-9390-a1d712a5cc5a) |
| 2 | fail | 20 | 45 | 55.9 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/82af7211-3a07-47b6-8c8d-5bf031b00fbc) |

## What was observed on a clean machine

Attempt 1:

- 11 min: `shpool not on PATH; preflight failed`
- 1 min: `systemd user manager unavailable (container without systemd init)`

Attempt 2:

- 15 min: `systemd user manager is unavailable in container (no systemd as PID 1); install_command in session-kit requires it and exits non-zero on the FAIL services check`
- 5 min: `Test temp directories in tests/test_doc_links.py, test_public_export.py, test_public_scan.py, test_release_artifact.py, test_facade.py, test_launch_log.py, test_model_launch.py, test_snapshot_contract.py used unwritable /work dir`
- 5 min: `Container umask 0002 creates group-writable files which _read_owner_file rejects as unsafe`
- 5 min: `test_commands has 2 pre-existing errors: same provider.log FileNotFoundError pattern`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

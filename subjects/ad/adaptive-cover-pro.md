# adaptive-cover-pro

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jrhubott/adaptive-cover-pro, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/adaptive-cover-pro

## Pinned environment

- Project commit: `c03d682477fdf5860e0e9c0ad69fa51d778e84ee`
- Test commit: `c03d682477fdf5860e0e9c0ad69fa51d778e84ee`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 37.1 to 37.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 20 | 37.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/fb5f1b6c-4a45-429a-b4b1-d670904d427e) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `Project requirements pinned homeassistant>=2026.3.0 and pytest-homeassistant-custom-component==0.13.365 which do not exist on PyPI (require Python 3.14+). Downgraded to homeassistant>=2025.1.4 and pytest-homeassistant-custom-component>=0.13`
- 20 min: `async_unload_services assumed entry state transitions to UNLOAD_IN_PROGRESS before call, but HA 2025.1.4 keeps it LOADED, causing services to never be removed on last-entry unload.`
- `2 integration tests remain failing due to HA version incompatibility: test_device_association.py (foreign entity removed during ACP setup) and test_template_tracker_immediacy.py (template refresh timing differs in HA 2025.1.4 vs 2026.3.0+).`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

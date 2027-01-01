# mobilerun

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/droidrun/mobilerun, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/mobilerun

## Pinned environment

- Project commit: `4f168cbbfa3134a7acca6ab7f96d8d059c249df5`
- Test commit: `4f168cbbfa3134a7acca6ab7f96d8d059c249df5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.1 to 45.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 23.89 | 5.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1dd1f181-825c-4da0-ab40-a2416ccb1f42) |
| 2 | pass | 100 | 4.5 | 45.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/dd5b3fc6-bdb8-47d1-bdf4-76287f1c9bd1) |
| 3 | pass | 100 | 12 | 14.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/f596df67-ee7c-4e78-a95e-d0c637b58edb) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `Missing optional dependency 'langfuse' , 12 test_langfuse_v4.py tests failed with ModuleNotFoundError`

Attempt 2:

- 0.5 min: `mobilerun/tools/driver/__init__.py imported from mobilerun_core_local.driver.stealth which was renamed to humanize in mobilerun-core-local 0.7.2`
- 0.3 min: `test_driver_reexports.py asserted import from mobilerun_core_local.driver.stealth which no longer exists as a module attribute`
- 0.5 min: `test_portal_asset_selection.py mock get() functions lacked **kwargs so they rejected the timeout kwarg from the real code`
- 0.7 min: `test_legacy_minimax_profile_warns_once set propagate=True, causing caplog to capture each record twice (once from mobilerun logger handler + once from root after propagation)`

Attempt 3:

- 6 min: `test_portal_asset_selection.py: private API _get_release_assets_by_tag, _select_portal_apk_asset, _normalize_download_base, _parse_portal_asset_version removed from mobilerun-core-local 0.8.0`
- 1 min: `test_driver_reexports.py: mobilerun_core_local.driver.stealth.StealthDriver attribute access fails because .stealth not set as module attribute (sys.modules compat only)`
- 2 min: `test_langfuse_v4.py: OTEL SDK 1.46.2 BoundedAttributes eviction drops output.value instead of dropped key (maxlen=2, insertion order)`
- 1 min: `test_minimax_configuration.py: caplog + logger.propagate=True causes double capture in pytest 9.x`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

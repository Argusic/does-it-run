# flyto-core

**Verdict: runs.** Argusic Score 89.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/flytohub/flyto-core, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/flyto-core

## Pinned environment

- Project commit: `f1d9c5ccfc232d87d649ce08e0d5292b84cbf9c7`
- Test commit: `f1d9c5ccfc232d87d649ce08e0d5292b84cbf9c7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 54.2 to 72.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 54.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/bfa2bf3e-b098-4f8e-ba68-dcfcd27c554e) |
| 2 | pass | 87.5 | 2 | 72.9 | 8 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/0675680e-f4b5-48f4-9708-8de56cdf4808) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `test_artifact_mutation_through_open_descriptor_is_detected failed , same-length write did not change fstat size`
- 2 min: `jsdom@29.1.1 requires Node >=20, container has Node 18.19`
- `ping binary not found in container`

Attempt 2:

- 1 min: `externally-managed-environment on Debian blocks system-wide pip install`
- 0.5 min: `playwright module missing for browser-dependent imports`
- 0.3 min: `jsdom v29 from npm requires Node.js >=20 but container has Node.js 18.19.1`
- `test_plugin_supply_chain::test_artifact_mutation_through_open_descriptor_is_detected fails with output capture (monkeypatched os.read collides with pytest capfd)`
- `test_browser_goto_ip_fallback::test_chromium_ip_connection_failure fails (requests channel=chrome but only chromium-headless-shell installed)`
- `test_verify_visual_diff: 3 tests fail (expected viewport 375x667 got 375x947 in this env)`
- `test_http_network_dns_outcome::TestPing fails (ping binary not in container)`
- `test_reverse_modules::test_04_list_and_get_frames fails (test ordering assumes prior reverse.attach)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

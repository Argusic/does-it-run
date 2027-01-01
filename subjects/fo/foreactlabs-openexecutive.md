# ForeactLabs/OpenExecutive

**Verdict: runs.** Argusic Score 45 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ForeactLabs/OpenExecutive, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/foreactlabs-openexecutive

## Pinned environment

- Project commit: `6c23d3eefa40ec592139be97e74276cf1b3d5f14`
- Test commit: `6c23d3eefa40ec592139be97e74276cf1b3d5f14`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 34.1 to 77.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 71.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c9399aff-7383-4255-b559-1239a1e57b1c) |
| 2 | fail | 20 | n/a | 34.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b44f4185-bfb3-4a5c-947c-8a80e2fe4932) |
| 3 | pass | 95 | 2 | 77.2 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/511e6d9e-2e1a-4ba7-a2d7-de9f12575755) |

## What was observed on a clean machine

Attempt 3:

- 5 min: `test_ack_alert_trust.py: 2 tests fail because MagicMock alert lacks routed_to_person_id, causing handle_ack_alert to reject valid ack requests`
- 5 min: `test_chat_app_card_buttons.py: test_slack_cards_go_out_as_plain_text_with_buttons fails because _send_cards calls get_decision_instance which queries missing SQLite table`
- 3 min: `test_content_trust.py: test_a_copied_decision_renders_with_its_source assertion fails because fact rendering format changed to include date on same line`
- `test_docker_dependency_layer.py: test_stale_lock_fails_the_sync fails because opencv-python wheel cannot build in dry-run env (AttributeError: module 'skbuild.cmaker' has no attribute 'CMaker')`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

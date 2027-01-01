# kern

**Verdict: runs.** Argusic Score 83.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/getkern/kern, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/kern

## Pinned environment

- Project commit: `19603ee0214e0f5c33915e015dbc5bd585e97969`
- Test commit: `19603ee0214e0f5c33915e015dbc5bd585e97969`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 6.2 to 13.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 86.67 | 3.5 | 13.9 | 6 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e51f3ad3-0c5a-47c9-a96c-b569aa9d6581) |
| 2 | fail | 80 | 2 | 6.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/633bf129-fe97-4e11-8b71-a668ccd1b854) |

## What was observed on a clean machine

Attempt 1:

- `XRTC system layer 'kern_compose::dotenv_tests' fails: Permission denied writing to /work/target (../../target from crates/kern-compose)`
- `commands::inspect::tests::a_box_cannot_forge_the_gpu_row_by_making_files_named_like_cards: mknod for character device requires root privileges`
- `gpu_grant::tests (11 tests): no NVIDIA GPU on this host`
- `sandbox_run::compose_config_and_up_agree_on_what_the_file_may_say: unprivileged user namespaces unavailable in this container`
- 15 min: `commands::tests::net_resource_tests::parse_volumes_guards_targets: XDG dirs not isolated from existing /tmp registry state`
- 5 min: `tui::tests::focused_field_gets_a_plain_language_help_line: backend help text (77 chars) exceeds 74-char truncation limit at width 80`

Attempt 2:

- 10 min: `parse_volumes_guards_targets test fails: /dev/foo subpath volume is rejected by resolve_volume`
- 3 min: `11 GPU grant tests fail: expected a grant from synthetic root but got error`
- 1 min: `a_box_cannot_forge_the_gpu_row test fails: GPU-related`
- 1 min: `focused_field_gets_a_plain_language_help_line TUI test fails`
- 1 min: `compose_config_and_up_agree integration test fails: unprivileged user namespaces unavailable`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

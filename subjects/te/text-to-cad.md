# text-to-cad

**Verdict: runs.** Argusic Score 66.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/earthtojake/text-to-cad, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/text-to-cad

## Pinned environment

- Project commit: `4eaf7459a95c0547b089ab53aa579c7597fab1d5`
- Test commit: `4eaf7459a95c0547b089ab53aa579c7597fab1d5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 31.9 to 55.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 55.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/297af85c-3e1c-4b91-845a-a4ecd2a11122) |
| 2 | pass | 100 | 30 | 31.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/e7f2ea2b-8d6c-41c5-a36a-cef0514c891f) |
| 3 | pass | 80 | 18 | 35.6 | 10 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9609a2f4-b929-4180-9a9f-c2c9e73eced5) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `cadgen-js node_modules missing, causing 'three' import failure in tessellation cache cross-language test`
- `cadgen-js test suite requires Node 22, container has Node 18`
- `rsync missing , viewer client bundle step skipped in bundle.sh`
- 3 min: `pytest collection collision: multiple test files named test_cli.py and test_skill_structure.py across different skill test directories`

Attempt 3:

- `rsync not available, CAD Viewer client dist not built`
- `Some daemon tests fail with SIGKILL (-9) due to OOM in container (test_daemon_artifacts, test_daemon_slots, test_flex_followups, test_lazy_sibling_import, test_main_module_survives_eviction, test_mesh_export_decorators, test_retired_render_`
- `test_import_is_cheap fails: 1753ms vs 400ms budget (container cold-start performance)`
- `test_real_supervisor_serves_status_while_a_watch_is_held fails (supervisor accept loop blocked)`
- `test_the_human_url_line_answers_the_first_request fails: 1.33s vs 1s budget`
- `Node.js ERR_MODULE_NOT_FOUND for 'cadgen-js' in some runtime tests (needs npm link)`
- `test_kernel_is_loaded_before_ready_but_not_at_namespace_import timeout (90s)`
- `test_legacy_model_warns_on_execution_and_stays_cached timeout (120s)`
- `test_malformed_render_metadata_is_rejected_in_python_and_shared_js timeout (10s) on Node subprocess`
- `test_a_failed_job_reports_failed_and_keeps_its_output - FAILED not found in output`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

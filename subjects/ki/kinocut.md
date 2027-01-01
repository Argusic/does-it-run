# kinocut

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/KyaniteLabs/kinocut, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/kinocut

## Pinned environment

- Project commit: `2c7cd936e9b6da28fc9d042ab211125d7acaf79f`
- Test commit: `2c7cd936e9b6da28fc9d042ab211125d7acaf79f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 57.8 to 85 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 57.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bd119ed0-a69b-4040-bec5-f567cca32fef) |
| 2 | pass | 100 | 0.5 | 85 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d3896114-2a20-4495-9a08-a19b10503f01) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `test_compat_matrix_skeleton.py::test_cli_ground_truth_run_end_to_end failed initially because OPENROUTER_API_KEY was set in the container environment, which the receipt writer's detect_cloud_keys() treats as a cloud credential`

Attempt 2:

- 2 min: `OPENROUTER_API_KEY env var present in container caused test_cli_ground_truth_run_end_to_end to fail (detect_cloud_keys returned True)`
- 5 min: `test_read_validator_exception_and_concurrent_mutation_cannot_return_material: same-size file write (8 bytes) didn't change stat markers on ext4 with 1s mtime granularity, so stat check passed but hash check raised different error message`
- 3 min: `test_source_mutation_during_geometry_probe_is_not_combined_with_old_hash: same-size file write (10 bytes) didn't invalidate hash cache key since stat markers unchanged`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

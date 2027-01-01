# tuicr

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/agavra/tuicr, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/tuicr

## Pinned environment

- Project commit: `9175dc95b97a0a7dd290d43d38385745a7fb7d40`
- Test commit: `9175dc95b97a0a7dd290d43d38385745a7fb7d40`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.8 to 14.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10.2 | 4.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/69a2a093-8b6b-43ba-96e6-16359a0ff9ff) |
| 2 | pass | 80 | 14 | 14.4 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/66135a6f-ce3e-455e-b8a5-9ebe209838de) |
| 3 | pass | 100 | 1 | 8.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/15a3fd25-a651-46da-b2dd-2f516d06bafa) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `2 of 1832 tests failed (should_discover_worktree_with_relativeworktrees_extension, default_preference_routes_reftable_repo_to_cli) , both require git extensions (reftable, relativeworktrees) added in git 2.48+, but container has git 2.43.0`

Attempt 2:

- `2 of 1828 unit tests failed: should_discover_worktree_with_relativeworktrees_extension and default_preference_routes_reftable_repo_to_cli , both require git >= 2.46 for reftable and relative-worktrees support, but the container has git 2.43`

Attempt 3:

- 7 min: `git 2.43.0 (system) does not support the reftable extension , test default_preference_routes_reftable_repo_to_cli failed`
- 7 min: `git 2.43.0 (system) does not support the relativeworktrees extension , test should_discover_worktree_with_relativeworktrees_extension failed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

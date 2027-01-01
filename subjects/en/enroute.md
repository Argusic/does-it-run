# enroute

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/enroute-sh/enroute, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/enroute

## Pinned environment

- Project commit: `bc0dc6efce9cbbce9a5368e594a9b28f18a12d40`
- Test commit: `bc0dc6efce9cbbce9a5368e594a9b28f18a12d40`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.4 to 10.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 9.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/be470dd8-4e7e-4331-8d3b-5421dc59c2ba) |
| 2 | pass | 100 | 33 | 10.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/68b91e59-d611-4415-a065-bb7beca0fec5) |

## What was observed on a clean machine

Attempt 1:

- `raft test file (5 tests) failed on first run: idle_repos_go_quiet, lagging_follower_catches_up_via_snapshot, members_are_every_logs_voters, replicated_push_and_failover all panicked with timeout/read-barrier errors`
- `crash test (acknowledged_writes_survive_sigkill) failed on first run: cluster did not become ready`

Attempt 2:

- `3 e2e tests failed: test 'an_atomic_push_lands_whole_or_not_at_all', 'an_atomic_push_refused_before_the_hook_does_not_ask_it', 'an_atomic_push_with_one_refusal_lands_nothing' , git 2.43.0 prints 'warning: redirecting to ...' to stderr on 'l`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

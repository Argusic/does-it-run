# starship

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/starship/starship, licensed ISC, written in Rust.

Evidence and recordings: https://argusic.com/subject/starship

## Pinned environment

- Project commit: `d4d0459c5c24ba8f64663af8714f7858d7fb357b`
- Test commit: `d4d0459c5c24ba8f64663af8714f7858d7fb357b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 14.5 to 80.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 80.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e2e9392e-4c5b-4f24-9b77-99b946bf9aff) |
| 2 | pass | 100 | 7 | 30.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/782f96ce-1a41-494b-b2f7-72c80fc8644b) |
| 3 | pass | 100 | 14.5 | 14.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7217975d-3e73-4be3-b121-218c8186459a) |

## What was observed on a clean machine

Attempt 1:

- 25 min: `Git 2.43.0 does not support --ref-format=reftable (requires 2.45+). COMMON_GIT_PROVIDERS and BARE_GIT_PROVIDERS test fixture arrays included reftable:true variants causing 97 test failures.`

Attempt 2:

- 0.5 min: `TERM=dumb causes get_prompt() to return "Starship disabled" early`
- 4 min: `Git 2.43 does not support --ref-format=reftable (requires git >=2.45), causing all reftable test fixtures to silently fail (git clone exits 129 with unknown option error)`
- 1 min: `shows_stashed and shows_stashed_with_count_unless_reftable tests are flaky: git stash --all does not reliably create stashes on git 2.43 in this container environment`

Attempt 3:

- 1 min: `Rust toolchain not installed`
- 1 min: `TERM=dumb causes starship to refuse rendering prompt (tests fail)`
- 8 min: `git 2.43.0 does not support --ref-format=reftable, causing all reftable fixture clones and git init --ref-format=reftable to fail silently`
- 3 min: `Stash tests (shows_stashed, shows_stashed_with_count_unless_reftable) are flaky - they pass in isolation but fail when run in the full test suite due to temp file + git stash --all interaction in create_stash`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

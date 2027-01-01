# beatify

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mholzi/beatify, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/beatify

## Pinned environment

- Project commit: `4369d58ca542e0ba9a7dfb012c9cdf33bf84936c`
- Test commit: `4369d58ca542e0ba9a7dfb012c9cdf33bf84936c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.6 to 18.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 4.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1a299c09-e503-47c1-b1b9-e85716d2ae7f) |
| 2 | pass | 100 | 1.5 | 18.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/863846b3-67e6-4f51-aeaa-402239ec3a14) |

## What was observed on a clean machine

Attempt 1:

- `Vitest requires Node.js >=22, container has v18`

Attempt 2:

- 3 min: `test_ma_first_song_no_previous_title hung with 25s asyncio.wait_for timeout because state progression mock returned playing state one call too late (call_count > 2 instead of > 1)`
- 2 min: `test_state_read_exception_does_not_skip_song hung with 25s asyncio.wait_for timeout because MA_PLAYBACK_TIMEOUT was not patched to a small value`
- 3 min: `vitest@5.0.1 requires Node >=22 but container has Node 18; vitest failed to start with SyntaxError`
- 2 min: `JS tests failed: navigator is not defined in vitest node environment; player-utils.js references navigator.hardwareConcurrency`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

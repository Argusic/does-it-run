# ReelCue

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bmz404/ReelCue, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/reelcue

## Pinned environment

- Project commit: `7c903d3e83dc0c1a4ba7ff2de86ee2580368cfa7`
- Test commit: `7c903d3e83dc0c1a4ba7ff2de86ee2580368cfa7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.2 to 5.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 5.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ede9be4c-b825-4d24-b484-8a5e1c647af2) |
| 2 | pass | 100 | 3.7 | 4.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4971d73b-0309-4ab6-a36e-87cfc25a2888) |

## What was observed on a clean machine

Attempt 2:

- `arrange.place_role_sequence has ambiguous truth-value check for numpy arrays on line 89 (if not loop_audios or not section_bounds_s)`
- `studio_mixer.full_mix_qc_report expects positional arg 'name' first (undocumented)`
- `studio_mixer.convolve_ir expects stereo IR (2D array) but error message is unhelpful`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

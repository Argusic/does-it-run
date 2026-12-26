# sdk

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vargHQ/sdk, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/run/8e0f1a4a-eee1-4c2b-977c-ff1e1ffb8de6

## Pinned environment

- Project commit: `85a0e4103ebba9d65e5c377c7f4ef47fcf1cf1fb`
- Test commit: `85a0e4103ebba9d65e5c377c7f4ef47fcf1cf1fb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 11 to 23.3 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 23.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8e0f1a4a-eee1-4c2b-977c-ff1e1ffb8de6) |
| 2 | pass with mocks | 92 | 0.06 | 11 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/73ce82f2-2f2d-45b0-809b-cfc2f11e6ed3) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `bun executable not in PATH - warnings test spawns 'bun' subprocess`
- 5 min: `11 magnific model definitions missing pricing field - 3 pricing tests failed`
- 2 min: `editly contain-blur video test timed out at 10s - ffmpeg needs ~13s`

Attempt 2:

- 12 min: `11 magnific model definitions (upscale-creative, upscale-precision, relight, style-transfer, remove-bg, expand, mystic, vfx, music, sound-effects, audio-isolation) had no 'pricing' field, causing 3 pricing tests to fail`
- `editly test 'portrait 9:16 image with zoompan - square image cover mode' timed out at default 5000ms bun test timeout`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

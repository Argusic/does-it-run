# was-node-suite-comfyui

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/WASasquatch/was-node-suite-comfyui, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/was-node-suite-comfyui

## Pinned environment

- Project commit: `23e1d4ad741c9cb36f2479b604658a7680447478`
- Test commit: `23e1d4ad741c9cb36f2479b604658a7680447478`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.2 to 6.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 5 | 6.4 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3225246b-21c5-495d-8af6-6db7f4b1af09) |
| 2 | pass | 100 | 5 | 2.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/4e932291-2b8d-493a-b01f-8ad4dffc63c7) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Frontend test file references web/was_pause.js but the actual file is web/was_pause.mjs`
- 1 min: `CUDA unavailable (no GPU) , ComfyUI requires --cpu flag to start without an NVIDIA driver`
- 3 min: `7/7 frontend JS tests still fail after the .mjs fix due to missing browser APIs (window, DOM) in Node.js VM module context; not fixable without a browser test runner`

Attempt 2:

- 1 min: `Test referenced was_pause.js but file is was_pause.mjs`
- 2 min: `VM context lacked window global needed by preview.mjs (imported by was_pause.mjs)`
- 1 min: `Mock app object lacked rootGraph property used by executionId()`
- 1 min: `Expected request body in test lacked client_id field that real code sends`
- 1 min: `button.callback() in test bypassed widget.disabled state; call fired request while button was visually disabled`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

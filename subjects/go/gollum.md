# gollum

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gollum/gollum, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/gollum

## Pinned environment

- Project commit: `d00fefc89be0ab22ab862a51299120a55ccd9280`
- Test commit: `d00fefc89be0ab22ab862a51299120a55ccd9280`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 7.5 to 16.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 17 | 16.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/20cc72b0-0290-4fad-8666-30a4d7d8ab72) |
| 2 | fail | 20 | n/a | 7.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4c97520b-a138-483a-9b8b-ebbd9625a231) |
| 3 | pass | 100 | 10 | 9.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/01253dd4-edb8-454a-9f91-5b865d10c8f3) |

## What was observed on a clean machine

Attempt 1:

- 13 min: `Ruby not available in container (no ruby binary found)`
- 2 min: `Ruby zlib standard extension failed to build during compile (missing zlib.h / no -fPIC .a)`
- 2 min: `Ruby psych (YAML) extension failed to build (missing libyaml headers and lib)`

Attempt 3:

- 9 min: `Ruby not pre-installed in container`
- 1 min: `Static libffi and libz .a files not compiled with -fPIC prevented linking shared extensions`
- 1 min: `Test assertion for octicons SVG icon format incompatible with octicons v19`
- `Integration tests require Selenium/Chrome (not available in container)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

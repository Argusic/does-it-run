# teardown

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/elvarofficial/teardown, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/teardown

## Pinned environment

- Project commit: `a91262ac1109051e014662d42ecb0b7bc1f113b1`
- Test commit: `a91262ac1109051e014662d42ecb0b7bc1f113b1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 9.3 to 83.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 0.5 | 18.6 | 1 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/18aabdda-76b8-453b-afb3-3721d19965ae) |
| 2 | pass | 100 | 3 | 83.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/552b595a-aaf7-4f70-aad8-5f8029e0cb49) |
| 3 | pass | 100 | 0.5 | 9.3 | 2 | 2 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/c907aa23-3178-4857-831c-f9f6b9e126d2) |

## What was observed on a clean machine

Attempt 1:

- `Software GL renderer (SwiftShader) renders ~16s/frame at 400x226, too slow for multi-frame video capture within reasonable timeouts`

Attempt 2:

- 20 min: `Default CHROMIUM_ARGS (--force_high_performance_gpu) fails in headless/CI container without physical GPU; Chromium WebGL context fails to initialize`
- 40 min: `page.screenshot() hangs indefinitely with WebGL+SwiftShader in Playwright 1.58.2 headless Chromium (30s timeout even after fonts load)`

Attempt 3:

- `Node.js v18.19.1 is installed but README recommends Node 20+; all operations succeeded regardless`
- `Video capture is very slow (~9 sec/frame) with SwiftShader software GPU renderer , no hardware GPU available in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# leafer

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/leaferjs/leafer, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/leafer

## Pinned environment

- Project commit: `c0850595df40b0056b5096f321544b82f5f71de6`
- Test commit: `c0850595df40b0056b5096f321544b82f5f71de6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.5 to 10.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.4 | 10.1 | 0 | 0 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/84f600ea-2f60-4b3c-8a57-4853e04d9047) |
| 2 | pass | 100 | 2 | 2.5 | 2 | 2 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/d957b2f2-3e94-4b04-96aa-f0cc54027b73) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `Root leafer-ui (web) package fails to load in Node.js due to CanvasRenderingContext2D not being defined (browser API requirement). This is expected for a browser-targeted package.`
- 1 min: `Node package requires either skia-canvas or node-canvas (napi) backend , neither was pre-installed.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

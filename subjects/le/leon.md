# leon

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/leon-ai/leon, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/leon

## Pinned environment

- Project commit: `a8f2052fb6d9e7ffac50b115f976709afa22d390`
- Test commit: `a8f2052fb6d9e7ffac50b115f976709afa22d390`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.9 to 9.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 6.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/748a9b05-ef70-4d5b-ac6d-8521b248a1b8) |
| 2 | pass | 100 | 8 | 9.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/87d49b9b-37fb-46e3-b107-cf9034365a43) |
| 3 | pass | 100 | 5.5 | 5.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/05c2bc2d-48a4-4a65-883d-77ab86d871f9) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `System Node.js version was v18.19.1, but Leon requires Node.js >=24.0.0. pnpm refused to install.`
- 3 min: `Setup failed at setupNinja: 'spawnSync unzip ENOENT' -- unzip is not in the container.`
- `2 integration tests failed: document-reader.spec.ts - Missing managed OCR resource: PaddleOCR-v6-small-det/inference.onnx`

Attempt 2:

- 3 min: `System Node.js v18 does not meet >=24 requirement`
- 1 min: `Ninja setup requires unzip command (not in container)`

Attempt 3:

- 1 min: `pnpm install blocked by Node.js >=24.0.0 requirement (system Node.js was v18.19.1)`
- 1 min: `postinstall setup failed at Ninja extraction because 'unzip' was not installed in the container (no root access)`
- 1 min: `2 integration tests (document-reader) failed: missing managed OCR resource PaddleOCR ONNX model files`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

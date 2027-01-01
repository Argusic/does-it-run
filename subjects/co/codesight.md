# codesight

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Houseofmvps/codesight, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/codesight

## Pinned environment

- Project commit: `f9a43d70f0a6538c845884242894d6c0c02f0950`
- Test commit: `f9a43d70f0a6538c845884242894d6c0c02f0950`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.6 to 3.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.2 | 3.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/4f650245-2b1c-4c71-af20-839c0cf54233) |
| 2 | pass | 100 | 2.9 | 2.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f7e4583c-a900-457b-a043-8a5005215308) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `import.meta.dirname is undefined on Node.js 18 (requires Node.js 21+) in tests/terraform-plugin.test.ts`
- 1.5 min: `WASI.getImportObject() not available on Node.js 18 WASI API (requires Node.js 21+)`

Attempt 2:

- 1.2 min: `WASI API mismatch: wasi.getImportObject() does not exist in Node 18 (property is wasi.wasiImport)`
- 0.8 min: `import.meta.dirname is not available in Node 18 (introduced in Node 22)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

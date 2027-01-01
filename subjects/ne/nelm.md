# nelm

**Verdict: runs.** Argusic Score 98.6 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/werf/nelm, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/nelm

## Pinned environment

- Project commit: `6a750357c83c8f0c5a90e8a38163976d8f7fe5f5`
- Test commit: `6a750357c83c8f0c5a90e8a38163976d8f7fe5f5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.1 to 29.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 13.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/e74cd169-4c3d-4504-9aa2-49316821a074) |
| 2 | pass | 97.14 | 29 | 29.6 | 7 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/73bd0bf3-c716-4cc3-a745-c38e6d65a809) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `pkg/chart test suite failed: Node.js 18.19.1 too old (requires >= 26)`
- 1 min: `ginkgo not found in PATH`
- 1 min: `go not installed in container`
- 1 min: `task binary not found`

Attempt 2:

- 3 min: `Go 1.27 not installed; installed go1.27.0`
- 2 min: `task not installed (needed for build/test)`
- 2 min: `Node.js v18 too old for TypeScript chart tests (requires >= 26)`
- 5 min: `TestPatchesDebug: json.Indent error message changed in Go 1.27 (expected 'invalid character [ exceeded max depth' but got 'exceeded max depth')`
- 4 min: `TestDecodeRelease_RejectsCorruptGzip: Go 1.27 json.Decoder no longer reads full gzip stream, so truncated trailers pass silently`
- 4 min: `TestMultipartFormatBoundary: Go 1.27 serialization produces 4 bytes less output, breaking exact limit assertions`
- `3 upstream Helm fork tests fail (TestRepeatableSave x2, TestK8sClientGoModVersion, TestTLSRegistryClientTestSuite) due to Go 1.27 incompatibility`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

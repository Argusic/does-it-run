# learn-harness-engineering

**Verdict: runs.** Argusic Score 89.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/walkinglabs/learn-harness-engineering, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/learn-harness-engineering

## Pinned environment

- Project commit: `77e7a3e21469dcbece2558086c8d91657abeaa40`
- Test commit: `77e7a3e21469dcbece2558086c8d91657abeaa40`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible, real run
- Valid runs: 3; wall time 6.7 to 16 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 30 | 14.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9a9135f0-c33a-43fd-a8d5-e9044109094d) |
| 2 | fail | 80 | 8 | 16 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/36a3ab5a-5e54-48ed-8188-0e88895f7490) |
| 3 | pass | 96 | 7 | 6.7 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/fc7328f4-b31d-46ea-a7f1-28cb032c5e1e) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `VitePress static build (npm run docs:build) exhausts heap on 512MB machine with 15 locales; OOM on node v18.19.1 even with --max-old-space-size=400`
- 3 min: `Electron startup errors: dbus connection failures, GPU process exit , expected in headless container`

Attempt 2:

- 2 min: `Electron SUID sandbox helper binary not configured correctly`
- 2 min: `Electron binary not fully installed in projects/project-{02,03,04,06}/starter and projects/project-{01,02,03,04,06}/solution`
- `npm engine warnings for langium and marked requiring node>=20`

Attempt 3:

- 2 min: `project-01 solution type errors: DocumentDetail.tsx setChunks type mismatch and qa-service.ts unused Chunk import`
- 3 min: `project-02 solution type errors: DocDetail setChunks, unused Chunk import, ImportPanel File vs string type mismatch, window.getContent type not found`
- 1 min: `project-03 solution type errors: same setChunks + unused Chunk + unused DocumentMetadata import + ImportPanel File vs string mismatch`
- 0.5 min: `project-04 solution type errors: same setChunks type mismatch`
- `shared project has pre-existing type errors (React imports, path resolution, unused Chunk) but is a base template not a standalone project`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

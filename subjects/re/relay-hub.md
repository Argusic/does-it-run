# relay-hub

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mocasus/relay-hub, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/relay-hub

## Pinned environment

- Project commit: `f8d83e8d5726ae840f1a9c708bc489d0f8711c21`
- Test commit: `f8d83e8d5726ae840f1a9c708bc489d0f8711c21`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.5 to 1.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3.5 | 1.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/36ce1996-2749-4184-8166-c73265c30b57) |
| 2 | pass | 100 | 41 | 1.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/53cd0b88-ec95-439d-8266-11d24db3083d) |

## What was observed on a clean machine

Attempt 2:

- 8 min: `Node.js 18.19.1 installed but project requires >=24`
- 1 min: `npm install-scripts not auto-approved for 4 packages (baileys, esbuild, protobufjs)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

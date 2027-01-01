# openmuse

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/CopilotKit/openmuse, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/openmuse

## Pinned environment

- Project commit: `b06caad7005ac5b6d2b451752a3794a6ae1759c1`
- Test commit: `b06caad7005ac5b6d2b451752a3794a6ae1759c1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 3; wall time 9.1 to 87.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 31.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a79ee9da-0ed7-472b-a3c2-90f65bbbdf71) |
| 2 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/615f6722-2cc8-4637-ab62-d488f32ee813) |
| 3 | pass with mocks | 92 | 8.5 | 9.1 | 2 | 2 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/36178b94-26f3-4d3f-a313-f947cb16cafc) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Node v18 was pre-installed but project requires >=22`
- 0.5 min: `pnpm not found in environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

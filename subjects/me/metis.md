# metis

**Verdict: runs.** Argusic Score 92.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Wholiver/metis, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/metis

## Pinned environment

- Project commit: `fb56c019b2a04a98a0b903195a246fc9ef959241`
- Test commit: `fb56c019b2a04a98a0b903195a246fc9ef959241`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 13 to 34.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.3 | 34.2 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/043b9adb-d7ce-4e6d-bbe7-a671f2e74de9) |
| 2 | pass | 93.33 | 76 | 13 | 6 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/67f5a27b-d696-47cc-bd4b-05a5acbfe3f9) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Electron chrome-sandbox not SUID root (non-root container)`
- `test/desktop-chat-scroll.test.ts: Electron requestAnimationFrame hangs with full Tailwind CSS in headless GPU-less env`
- `test/terminalbench-adapter.test.ts: adapters/harbor_tb/agent.py missing (excluded from npm package)`

Attempt 2:

- 2 min: `Node.js v18 is installed but project requires >=22.19.0`
- 1 min: `npm test -- --run passes duplicate --run to vitest causing crash`
- 1 min: `Electron SUID sandbox needs root:root + 4755 permissions (no sudo available)`
- 1 min: `desktop npm dependencies (react, @tailwindcss/postcss) missing when running Desktop tests from root`
- `test/terminalbench-adapter.test.ts expects adapters/harbor_tb/agent.py which is excluded by .gitignore`
- `test/desktop-chat-scroll.test.ts Electron timing test fails in headless Xvfb (expected SCROLL_RESULTS undefined)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

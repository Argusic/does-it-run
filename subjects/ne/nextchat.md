# NextChat

**Verdict: runs.** Argusic Score 95 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ChatGPTNextWeb/NextChat, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/nextchat

## Pinned environment

- Project commit: `5d91d55e008ead1ed775eb5c20afd7cd92028c5f`
- Test commit: `5d91d55e008ead1ed775eb5c20afd7cd92028c5f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 63.3 to 63.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 13 | 63.3 | 4 | 3 | standard | reviewed on 2027-01-02 | [run](https://argusic.com/run/19d9311c-83cd-4b88-9ff7-d584deaa380c) |

## What was observed on a clean machine

Attempt 1:

- 6 min: `yarn.lock had entries pointing to Chinese mirror (mirrors.huaweicloud.com) which timed out (caniuse-lite, eslint-plugin-unused-imports, eslint-rule-composer, typescript)`
- 3 min: `eslint-plugin-unused-imports@3.2.0 crashed ESLint with Cannot read properties of undefined (reading loc) during next build`
- 2 min: `Missing bufferutil and utf-8-validate (optional ws deps) broke rt-client import`
- `Production next build OOM-killed during Collecting page data static generation`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

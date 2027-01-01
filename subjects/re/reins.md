# reins

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pegasi-ai/reins, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/reins

## Pinned environment

- Project commit: `d5bc85ddfc9ad13ec22925c63312f85da94b96a7`
- Test commit: `d5bc85ddfc9ad13ec22925c63312f85da94b96a7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.7 to 17.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 17.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8b33ff1f-d38c-4e7e-9983-c68373e36822) |
| 2 | pass | 100 | 18 | 6.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/496c8051-0ab3-4afd-a3b4-698bb555f6b4) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `package.json had dangling 'winston': '^3.11.0' inside the keywords array instead of keywords array item`
- 0.5 min: `inquirer v9 is ESM-only but project compiles to CommonJS (tsc module: commonjs), so require() of inquirer/lib/index.js fails`
- 2 min: `3 scan tests expected exit code 1 but Node 18.19.1 is flagged as vulnerable by isNodeVersionVulnerable (< 22.14.0), producing EXPOSED verdict (exit code 2)`

Attempt 2:

- 1 min: `package.json had a malformed entry: "winston": "^3.11.0" was embedded in the keywords array instead of dependencies, causing EJSONPARSE`
- 1 min: `inquirer v9 is ESM-only and could not be require()'d from CommonJS output, causing ERR_REQUIRE_ESM at runtime`
- 2 min: `NODEJS_VERSION check returned 'FAIL' on Node 18, causing exit code 2 instead of 1 expected by 4 scan tests`
- 1 min: `npm test script used test/**/*.test.mjs glob which Node 18's --test flag could not resolve`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

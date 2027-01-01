# answer-me-with-html

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/QingYunA/answer-me-with-html, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/answer-me-with-html

## Pinned environment

- Project commit: `9e8a88a62411f9fff21a33c5d4a79ca928e6a64e`
- Test commit: `9e8a88a62411f9fff21a33c5d4a79ca928e6a64e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.2 to 9.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.1 | 3.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7998b1f5-b301-4912-beab-513c47122b09) |
| 2 | pass | 100 | 0.5 | 1.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0c46a2c0-6ce3-4df2-b33d-5a55d6ec2809) |
| 3 | pass | 100 | 1 | 9.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8509a68d-1690-48c3-ac9d-7d0d778b8d75) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `Node.js 18 (v18.19.1) below required >=20; npm install emits EBADENGINE warnings for marked and @dagrejs/dagre`
- 2 min: `npm test script uses --test-timeout flag not supported in Node 18`
- 5 min: `Node 18 test runner has issues with long-running test files (robustness.test.js takes ~70s); combined run needed 60+ seconds`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

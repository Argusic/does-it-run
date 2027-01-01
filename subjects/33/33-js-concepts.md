# 33-js-concepts

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/leonardomso/33-js-concepts, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/33-js-concepts

## Pinned environment

- Project commit: `16d0d95c02b19df6a8c841f1a0012d7b7367a340`
- Test commit: `16d0d95c02b19df6a8c841f1a0012d7b7367a340`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 4.4 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.05 | 7.8 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e48e2ac6-2954-4ee0-8727-737d86014160) |
| 2 | pass with mocks | 92 | 0.15 | 8 | 8 | 8 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/17056578-84cd-4786-b5f8-54d5f57cd1c3) |
| 3 | pass | 100 | 0.05 | 4.4 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c3825bbf-2fed-4bb6-af89-5979dd11856e) |

## What was observed on a clean machine

Attempt 1:

- 0.1 min: `vitest 4.x requires Node 20+ (styleText export); Node 18 in container`
- 2 min: `ES2023+ features missing in Node 18 (Array.prototype.toSorted/toReversed/toSpliced, Object.groupBy)`
- 1 min: `File and CustomEvent constructors not available in Node 18`
- 3 min: `WeakMap/WeakSet Symbol keys not supported in Node 18 V8`
- 1 min: `URL.createObjectURL not implemented in jsdom 24`
- 2 min: `Node 18 native FormData returns internal File type without preserving custom File.name property`

Attempt 2:

- 0.1 min: `vitest 4.x requires Node >=20, but Node 18 is installed`
- 0.05 min: `jsdom 27.x requires Node >=20`
- 0.2 min: `ES2023+ array methods (toSorted/toReversed/toSpliced) not available in Node 18`
- 0.1 min: `Object.groupBy not available in Node 18`
- 0.1 min: `File global not available in Node 18`
- 0.05 min: `CustomEvent not available in Node 18 outside jsdom`
- 0.05 min: `URL.createObjectURL/revokeObjectURL not available outside browsers`
- 0.1 min: `Symbol-as-WeakMap-key not supported in Node 18`

Attempt 3:

- 0.5 min: `vitest 4.x requires Node 20+ (Node 18 available)`
- 0.3 min: `ES2023+ methods missing in Node 18 (toSorted, toReversed, toSpliced, Object.groupBy)`
- 0.1 min: `CustomEvent not available in Node 18`
- 0.1 min: `URL.createObjectURL not implemented in jsdom 25`
- 0.1 min: `File not available globally in Node 18`
- 0.2 min: `Symbols as WeakMap keys not supported in Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

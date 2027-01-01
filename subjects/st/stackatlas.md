# stackatlas

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/brunnojob/stackatlas, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/stackatlas

## Pinned environment

- Project commit: `1bdca15d4795c759dcb89334ceedc88dfcaaf7e6`
- Test commit: `1bdca15d4795c759dcb89334ceedc88dfcaaf7e6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.9 to 10.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 10.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/df535ad7-a757-40e9-80f4-b59321490932) |
| 2 | pass | 100 | 2 | 4.9 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/01444ff4-cf79-4efa-9569-636688c15011) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Container has Node.js v18.19.1, project requires >=22.12.0`
- 8 min: `tsconfig.test.json used moduleResolution: 'NodeNext' which requires .js extensions on all relative imports, causing type errors in test files`
- `Other test files (health, infrastructureImport, presets, snapshot, topologyExport) have pre-existing TypeScript errors with NodeNext resolution and Dexie type incompatibility`

Attempt 2:

- 1 min: `Node.js 18 installed, project requires >=22.12`
- 3 min: `Test TypeScript compilation failed: import paths missing .js extensions under NodeNext moduleResolution`
- 2 min: `Dexie import not constructable with NodeNext + esModuleInterop`
- 1 min: `Test tsconfig missing DOM lib, causing RequestInfo and IDBTransaction not found errors`
- 1 min: `Readonly array type mismatch in health.test.ts with as const`
- 1 min: `Implicit any types and possibly undefined properties in infrastructureImport and presets tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# scriptc

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vercel-labs/scriptc, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/scriptc

## Pinned environment

- Project commit: `05021faf2ffa6bdd9cc6529f9321ef726219a830`
- Test commit: `05021faf2ffa6bdd9cc6529f9321ef726219a830`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 25.9 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 26 | 25.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/402e85d4-32d9-4b51-b8d9-582730e88c44) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c260a2aa-962e-4b97-a5f6-d183dd3231b3) |
| 3 | pass | 100 | 39 | 39.6 | 10 | 10 | standard | not yet reviewed | [run](https://argusic.com/run/fab864dc-4a5d-4689-9692-34237849ee7d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18 installed but project requires 24+; pnpm not found`
- 13 min: `LLVM native helper binary missing: /work/repo/packages/llvm-linux-x64-gnu/bin/scriptc-llvm-codegen does not exist , SC3003 error on any compile`
- 8 min: `Runtime pack missing: @scriptc/runtime-linux-x64-gnu had no artifacts dir or runtime-pack.json , SC3003 error after LLVM helper was fixed`
- 1 min: `clang not on PATH: linker failed with ENOENT when trying to link final executable`

Attempt 3:

- 1 min: `Node.js v18 installed but project requires >=24`
- 1 min: `pnpm not available`
- 2 min: `Native LLVM helper binary missing from workspace`
- 2 min: `Runtime pack artifacts missing from workspace`
- 2 min: `ABI version mismatch: compiler expects v4, runtime pack has v54`
- 1 min: `Runtime pack version mismatch: package.json had 0.1.7 but runtime pack is 0.6.0`
- 1 min: `No clang linker on PATH for native linking`
- 2 min: `Runtime pack contains unsupported 'speed' flavor`
- 1 min: `Runtime pack minimum_os is 'glibc 2.34' but compiler expects 'glibc 2.36'`
- 3 min: `Runtime pack variant conditions use 'workers' feature not present in compiler`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

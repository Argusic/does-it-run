# NextFloor

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/therealMRBK/NextFloor, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/nextfloor

## Pinned environment

- Project commit: `1b829b9719cf2e53da6550b969c73a77c83896cb`
- Test commit: `1b829b9719cf2e53da6550b969c73a77c83896cb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.2 to 19.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 19.3 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1ae816db-40b8-45ee-b57e-5c9832723c87) |
| 2 | pass | 100 | 10 | 11.2 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/644962f3-887a-4558-9201-8e4867a233d5) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `Node.js 18 is too old - project requires Node >=22.12 for .ts tests, crypto.subtle, DecompressionStream(deflate-raw), mock.timers.enable(object), navigator, and CustomEvent. CI uses Node 24.`
- 1 min: `npm test script uses node --test src/**/*.test.ts which does not expand globs and needs Node 22+ for .ts native execution.`
- `Python teardown error: frontend.remove_extra_js_url fails with KeyError frontend_extra_module_url in async_unload_entry.`

Attempt 2:

- 5 min: `Node 18 DecompressionStream does not support deflate-raw format needed by Sweet Home 3D ZIP import`
- 2 min: `tsx test sandbox does not expose CustomEvent and crypto globals`
- 2 min: `npm test script used node --test which does not support .ts files without a loader`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

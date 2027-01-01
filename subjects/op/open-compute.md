# open-compute

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/elliothux/open-compute, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/open-compute

## Pinned environment

- Project commit: `7b4e634411997a332a1e567de717119fd45bf87b`
- Test commit: `7b4e634411997a332a1e567de717119fd45bf87b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 24.3 to 78.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 76 | 78.7 | 8 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/8e0f7344-ddab-44ac-b65e-ecf22675a342) |
| 2 | pass | 100 | 39 | 39.3 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/f990307e-bcd2-499a-8b87-7b6a5ef3c9c9) |
| 3 | pass | 100 | 15 | 24.3 | 5 | 5 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/11d44fe7-3c44-428a-9f72-fe5f93d90cf4) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Rust toolchain not installed`
- 2 min: `Bun not installed`
- 1 min: `Git LFS not installed`
- 3 min: `lsof not found (runtime tests require it)`
- 2 min: `Node.js v18 cannot build dashboard (rolldown needs styleText from node:util, Node 21+)`
- `5 runtime lib tests fail concurrently but pass individually (compile_stdout_*, reader_panic, concurrent_same_digest)`
- `JS runtime assets tests fail (2 of 498) due to test infrastructure expectations unmet in this environment`
- `Browser runtime tests fail (no chrome-headless-shell installed)`

Attempt 2:

- 5 min: `Node.js v18.19.1 is too old for rolldown (needs styleText from node:util, requires Node 20+)`
- 5 min: `git-lfs not installed; LFS pointer files for Pyodide, tessdata, and xberg-tesseract-cache not materialized`
- 3 min: `OPEN_COMPUTE_BUILD_WORKERD_ARCHIVE and OPEN_COMPUTE_BUILD_CADDY env vars required; workerd and caddy release assets needed downloading`
- 1 min: `third_party/workerd and third_party/gitserver submodules not initialized, needed for runtime build`
- 2 min: `Dashboard build with bun fails on @cloudflare/config (requires Node, rejects bun)`

Attempt 3:

- 1 min: `System Node.js 18.19.1 lacks node:util.styleText and is too old for @cloudflare/config (needs >=22.18)`
- 1 min: `No bun 1.3.14 in environment`
- 5 min: `No Rust toolchain installed`
- `No git-lfs installed`
- 1 min: `gate.py failed first run: capnp crate not cached for offline test build`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

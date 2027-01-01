# sculta

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wrong-nebula/sculta, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/sculta

## Pinned environment

- Project commit: `7d8270ed9256eaad00a9d24478afb06756567d8f`
- Test commit: `7d8270ed9256eaad00a9d24478afb06756567d8f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.7 to 53.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 21 | 20.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/940b8b88-6df9-431c-8600-e71c7a9455ad) |
| 2 | pass | 100 | 0.02 | 1.7 | 0 | 0 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/7f126561-e87d-47b4-b136-f374e9ac8c0f) |
| 3 | pass | 90 | 22 | 53.3 | 8 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/45a0fe38-a0df-4b50-99e8-4cb63f8867c8) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `cargo test failed: test_parametric_def_macros stack overflow on Rust 1.101.0 with default stack (test uses deep def-macro recursion that exceeds 2MB default Rust test stack)`

Attempt 3:

- 9 min: `No Rust toolchain in container (rustc/cargo not found); native 'cargo build' path from README blocked`
- 3 min: `Python test harness missing tiktoken (PEP 668 externally-managed env refused pip install)`
- 6 min: `Stale FDM printer-count baselines: product now ships 20 printers (16 FDM + 3 SLA + 1 SLS, added bambu_x2d/bambu_x2d_dual) but harness hardcoded 18 printers / 14 FDM`
- `MCP tools/list token budget baseline <800 o200k vs actual 1297 tokens (AGENTS.md documents ~1,300 o200k); failed T1-13-4, T2-12-2/5, T3-11, T4-04/05`
- `Zero-bloat binary-size baselines stale: sculta native ~7.6-8.2MB & wasm/sculta.wasm 3,450,340 bytes vs baselines 1,818,160 / <800KB (AGENTS.md documents ~6-9MB native, ~3MB WASM); failed T2-13-3/4`
- `DFM 'sculta-print check --json' no longer emits top-level 'face_severities' key (now checks/stats/issues); T3-16, T4-08 reference stale key`
- `Git zero-bloat diff tests fail: detached-HEAD snapshot has no 'main' branch, 'git merge-base main HEAD' errors; T2-13-1/2 environment-only`
- 12 min: `'cargo test --release' (LTO) exceeds harness's 180s timeout in this container; T2-13-5, T3-12`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# Morsel

**Verdict: runs.** Argusic Score 58 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tomlin7/Morsel, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/morsel

## Pinned environment

- Project commit: `49377ac0dac23c5ec0c667891f1c9d3219540b7c`
- Test commit: `49377ac0dac23c5ec0c667891f1c9d3219540b7c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 1 to 6.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 96 | 6 | 6.1 | 5 | 4 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/c903a645-f37e-41f0-9239-be688dd31afa) |
| 2 | fail | 20 | n/a | 1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/57f49fb2-f7a2-4e49-87ae-1b3b84c0819e) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Missing gpuix workspace directory referenced in package.json`
- 1 min: `Missing src/ai/promptLibrary.ts and PromptLibraryModal.tsx source files`
- 1 min: `Missing openPromptLibrary and insertPromptTemplate properties in CommandContext type and AppShell context`
- 0.5 min: `Missing @codemirror/view, @codemirror/language, @lezer/highlight dependencies in www/package.json`
- `Tauri Rust backend cannot compile: system packages glib-2.0-dev, libgtk-3-dev, webkit2gtk-4.1-dev not available (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

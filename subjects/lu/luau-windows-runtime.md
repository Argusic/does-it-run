# luau-windows-runtime

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ghost075364/luau-windows-runtime, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/luau-windows-runtime

## Pinned environment

- Project commit: `ddc63f6da0f571b0bee1f1717047fe15e216bc37`
- Test commit: `ddc63f6da0f571b0bee1f1717047fe15e216bc37`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 14.7 to 14.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 14.7 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/a0bcfffb-52a0-4e17-b8c1-8fedc59fd8b8) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Rust library target names cannot contain hyphens`
- 5 min: `Hyphens in Rust identifiers rejected by rustc 1.100.1`
- 3 min: `Hyphens in Luau identifiers in test files rejected by Luau parser`
- 2 min: `global_version test had wrong prefix length (5 instead of 21)`
- 1 min: `1e-6 and [0-9] patterns in test files incorrectly changed by identifier fix`
- `roblox deserializeModel/deserializePlace tests: xml.rbxlx missing for expanded-terrain-published directory in submodule`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

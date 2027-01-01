# okf

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/serradura/okf, licensed Apache-2.0, written in Ruby.

Evidence and recordings: https://argusic.com/subject/okf

## Pinned environment

- Project commit: `a8f8853c24ceb532e70bbd3061ad631bc6afd04b`
- Test commit: `a8f8853c24ceb532e70bbd3061ad631bc6afd04b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 19 to 24.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 19 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/a16d43e5-45c5-4e56-97e8-a59714cd0107) |
| 2 | pass | 100 | 18 | 24.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/edd8219e-3d3e-43b7-a4ab-6b2f1cc22532) |

## What was observed on a clean machine

Attempt 1:

- 12 min: `Ruby not installed in container - no Ruby, gem, or bundle found`
- 4 min: `okf-mcp sibling gem test fails in root rake - mcp gem ~> 1.11.0 not available`
- 1 min: `Server /data endpoint not found`

Attempt 2:

- 4 min: `Ruby 3.3.6 not pre-installed in container; compiled from source via ruby-build`
- 3 min: `zlib C extension failed to build during ruby-build , zlib.h missing (no zlib1g-dev)`
- 3 min: `psych (Ruby YAML C extension) failed to build , libyaml-dev missing`
- 2 min: `Ruby library files in wrong directory , make install failed due to missing extensions`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

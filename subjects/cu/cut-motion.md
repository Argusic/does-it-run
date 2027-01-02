# cut-motion

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Endless1936/cut-motion, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/cut-motion

## Pinned environment

- Project commit: `497bb076c902369ad83f2b746b9c1093f24675ed`
- Test commit: `497bb076c902369ad83f2b746b9c1093f24675ed`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 3.7 to 3.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 16 | 3.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/0cb4f642-c0fa-4456-83c6-30086529c33e) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `check-environment.sh uses 'grep -q' in piped ffmpeg output causing SIGPIPE with set -o pipefail`
- 5 min: `Node.js 18 found but project requires Node.js 22+`
- 3 min: `Missing node_modules/gsap and hyperframes for composition-builder and other tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

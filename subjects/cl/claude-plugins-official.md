# claude-plugins-official

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/anthropics/claude-plugins-official, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/claude-plugins-official

## Pinned environment

- Project commit: `58267944f92187b7d6a1c822165c96c81c864806`
- Test commit: `58267944f92187b7d6a1c822165c96c81c864806`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run, run with mocked services
- Valid runs: 3; wall time 6.1 to 59.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 59.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c25ed6fd-b8a8-4fd9-b1b6-05a32ee6ae22) |
| 2 | pass | 100 | 6 | 6.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2507681f-4658-488e-bfc8-f0721402cbc5) |
| 3 | pass with mocks | 92 | 27 | 27.4 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/8003f59e-a165-4de5-9b79-f3788b2ccc31) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `4 agent .md files had YAML frontmatter parse failures because validate-frontmatter.ts's quoteSpecialValues() treated '|' (a YAML block scalar indicator) as a special character needing quoting, producing invalid YAML`
- 1 min: `npm install -g failed with EACCES (no root permissions)`
- 1 min: `bun not pre-installed in the container; required for MCP server TypeScript files`

Attempt 3:

- 1 min: `pip install --user was blocked by the externally managed Python environment (PEP 668).`
- 8 min: `The full security-guidance test run exhausted the 40 GB filesystem under /tmp, causing one assertion failure and eight setup errors.`
- 2 min: `Bun's official installer failed because unzip was unavailable and system packages could not be installed.`
- 2 min: `fakechat POST /upload returned 500 when the request body contained no form data.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

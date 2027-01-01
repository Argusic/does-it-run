# pydantic-ai-skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/DougTrajano/pydantic-ai-skills, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/pydantic-ai-skills

## Pinned environment

- Project commit: `840f217c7b70003be3c2d79d2f2fe8a2532a913f`
- Test commit: `840f217c7b70003be3c2d79d2f2fe8a2532a913f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 18 to 48.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 48.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/51123a47-99a9-4b0c-95dc-f5dbdf2e5ef4) |
| 2 | pass | 100 | 5 | 18 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5f993fc0-46ab-4858-95d3-a2df680d4686) |

## What was observed on a clean machine

Attempt 1:

- 55 min: `Installed latest pydantic-ai-harness 0.59/slim 2.59 changed the Skills contract: construction-time apply yields a placeholder ('skills') because libraries are read in for_run, so every skill_names/catalog test saw ['skills'] and 58 tests fa`
- 2 min: `SkillPackage has no files_empty() attribute from a previous partial patch`
- 3 min: `RunContext slice: Skills.for_run needs ctx.workspace; agent.run without a workspace raises UserError 'Skills needs a workspace'`
- 2 min: `Harness 0.36+ moved frontmatter-name mismatch and overlong-description validation from construction ValueError to for_run UserWarning`
- 1 min: `mypy arg-type error in _render_leaf over the widened instruction union type`

Attempt 2:

- 30 min: `pip install resolves pydantic-ai-harness to 0.79+ and pydantic-ai-slim to 2.79+ which break the code , harness 0.31+ moved Skills from a plain class to AbstractCapability changing apply() behavior; slim 2.65+ changed the doc_descriptions pr`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# mattpocock-skills-zh-CN

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vinvcn/mattpocock-skills-zh-CN, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/mattpocock-skills-zh-cn

## Pinned environment

- Project commit: `3f92a83668ef8f303e6278f31c49fed9543cbc51`
- Test commit: `3f92a83668ef8f303e6278f31c49fed9543cbc51`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 3.5 to 15.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.3 | 15.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/31a68a29-817f-4d8d-814a-8bcf23cf1e66) |
| 2 | fail | 20 | n/a | 4.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9918d00c-3fce-4df0-8b65-84d4ce43a842) |
| 3 | pass | 100 | 0.5 | 3.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/e56b965d-77b9-4fbf-8a52-e13ca5d17955) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `SKILL_NAMES array in rewrite-references.mjs had 35 entries but source has 38 skills (3 in-progress skills implement-spec, pr, retro were missing)`
- 0.5 min: `EXPECTED_SKILLS in verify.mjs was 35 but 38 built`
- 0.5 min: `Test assertions expected 35 candidates but got 38`
- 0.5 min: `package.json description said 35 skills but has 38`
- 1 min: `grill-me SKILL.md body had 'grilling' without leading slash so the cross-skill reference rewriter could not prefix it to zh-grilling`

Attempt 3:

- 0.5 min: `ERR_MODULE_NOT_FOUND: cannot find package 'yaml'`
- 0.5 min: `test expected 35 skills but build outputs 38 (in-progress bucket added beta skills)`
- 0.5 min: `test expected /zh-grilling in grill-me body but content says 'grilling' (backtick-wrapped without /-prefix)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

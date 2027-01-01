# adritian-free-hugo-theme

**Verdict: runs.** Argusic Score 98.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zetxek/adritian-free-hugo-theme, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/adritian-free-hugo-theme

## Pinned environment

- Project commit: `924e081ed87cea0c81002897ed22fe77074319ea`
- Test commit: `924e081ed87cea0c81002897ed22fe77074319ea`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.1 to 20.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 52 | 20.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/59dc36a3-002f-443c-8396-740a477dc415) |
| 2 | pass | 97.5 | 8 | 9.1 | 8 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/6e686c3c-7594-4746-a3e9-1b055d93d3a9) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Hugo binary not found in container`
- 2 min: `Go binary not found (required by Hugo modules)`
- 3 min: `Node.js v18 too old for png-to-ico ESM module (requires >=20)`
- 1 min: `RTL visual snapshot blog-post-ltr.png had 2px height difference from font metrics`
- `npm test OOM when running build+scripts+e2e main+e2e no-menus concurrently`

Attempt 2:

- 0.5 min: `Hugo binary not found (required >= 0.158.0)`
- 1 min: `generate-favicon-ico.js uses require() for ESM-only module png-to-ico`
- 2 min: `Go binary not found (Hugo module imports need it)`
- 1 min: `.Site.Language.Direction fails (didn't exist in Hugo 0.145.0)`
- 1 min: `Dart Sass not found (SCSS compilation)`
- 2.5 min: `$img.Width/$img.Height = 0 for resources.Get images in Hugo 0.172.1`
- 0.5 min: `Test warnCount threshold (20) exceeded by Dart Sass deprecation warnings (53)`
- `Node.js 18.19.1 < 20 required by Playwright for e2e tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

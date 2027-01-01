# design-extract

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Manavarya09/design-extract, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/design-extract

## Pinned environment

- Project commit: `795aac2f28ae9a7957307f22f8181997edc73ea6`
- Test commit: `795aac2f28ae9a7957307f22f8181997edc73ea6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 6.9 to 17.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 17.3 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/b60c2afb-9d5c-4802-a302-eb5f0e94e291) |
| 2 | fail | 20 | n/a | 6.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ce3579be-adff-46fe-bc5c-bacc013a43f6) |
| 3 | pass | 100 | 17 | 16.4 | 9 | 9 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/20c188ae-fa74-4842-9c92-9eaa6a415797) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node v18 present but package.json requires node >=20`
- 1 min: `website/lib/integrations/setup.js: ACTION_REF = 'v13.3.2' mismatched package.json v13.4.1`
- 2 min: `CLI missing debt command , tests/debt-hostile.test.js expected it`
- 3 min: `CLI missing rebuild command , tests/rebuild-cli.test.js expected it`
- 2 min: `CLI missing retheme command , tests/retheme.test.js expected it`
- 1 min: `CLI missing robustness command , tests/robustness-cli.test.js expected it`

Attempt 3:

- 2 min: `import ... with { type: 'json' } syntax unsupported in Node.js 18`
- 1 min: `import.meta.dirname unsupported in Node.js 18`
- 1 min: `website/ files treated as CJS but use ESM syntax`
- 2 min: `commander@15.0.0 requires Node.js >=22.12.0`
- 2 min: `cli-spinners@3.4.0 uses import attributes (Node.js 20+)`
- 2 min: `string-width@8.2.1 uses /v regex flag (Node.js 20+)`
- 1 min: `ACTION_REF in setup.js out of sync with package.json version`
- 2 min: `7 tests reference CLI commands (debt, retheme, rebuild, robustness) not wired up in bin/design-extract.js`
- 1 min: `Timing-sensitive test fails on slow environments (100ms threshold)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

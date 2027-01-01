# design-studio

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Tiledesk/design-studio, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/design-studio

## Pinned environment

- Project commit: `b72ebaa8c73aa000741daf4d91378eb8bd2dfa7b`
- Test commit: `b72ebaa8c73aa000741daf4d91378eb8bd2dfa7b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 15.5 to 28.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 28.5 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/8db85615-9792-4c0d-b3f9-ce84d83bfe8b) |
| 2 | fail | 80 | 4 | 15.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/d7e5f3d7-1a7e-41b4-b842-09d4dfbd7d0a) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `Broken spec files with wrong component class names (17 files): toogle, advanced, cds-action-speech-form, cds-action-reply-button, cds-action-reply-voice-text, attributes-dialog, operand/operation/operator (v2), cds-action-email, cds-action-`
- 2 min: `Missing @ionic/angular module in user-typing.component.spec.ts`
- 1 min: `app.component.spec.ts tested non-existent title property`
- 5 min: `No Chrome browser installed in the container`
- `191 of 334 unit tests fail at runtime due to missing provider/pipe/module mocks in spec files (pre-existing test quality issues)`
- 1 min: `test.ts lacked require.context for spec discovery`

Attempt 2:

- 2 min: `TypeScript compilation errors in 16 spec files: imported class names did not match exported names (e.g. ToogleComponent vs CDSToogleComponent, AdvancedComponent vs CDSAdvancedComponent). Pre-existing issue.`
- 1 min: `Karma test runner was configured for interactive Chrome (singleRun: false, browsers: ['Chrome']) with no Chrome binary available.`
- 1 min: `src/test.ts was missing require.context() to load spec files, causing 0 tests to execute.`
- `191 of 334 pre-existing tests fail at runtime due to missing Angular module imports in spec files (no TranslateModule, HttpClientTestingModule, MatDialogModule, etc.).`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

# reactjs-interview-questions

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sudheerj/reactjs-interview-questions, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/reactjs-interview-questions

## Pinned environment

- Project commit: `55b7d491cd74c7b37f9352f3b2420d66e7187951`
- Test commit: `55b7d491cd74c7b37f9352f3b2420d66e7187951`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 9.2 to 17.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 17.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a40d8c26-dd79-41af-972b-b8f4a524f8fc) |
| 2 | fail | 20 | n/a | 9.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d0211192-7786-456c-9bfd-50fd41556e3e) |
| 3 | pass | 100 | 35 | 11.2 | 8 | 8 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/37b75f1f-44ea-44e9-b860-8ac59de03b29) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `coding-hooks: vite 8 requires Node 20+, TS errors in 3 files`
- 1 min: `coding-exercise: default test looked for 'learn react' which doesn't exist`
- 1 min: `theme-switcher: unused 'Provider' import with verbatimModuleSyntax`
- `todo-app: @rolldown/binding-win32-x64-msvc requires Windows platform`

Attempt 3:

- 2 min: `coding-exercise test scaffold expected 'learn react' text not present`
- 3 min: `coding-hooks: Vite 8 requires Node 20+ (have Node 18)`
- 1 min: `coding-hooks: useDebounceCallback.ts imported time from node:console (unused, incompatible)`
- 2 min: `coding-hooks: useThrottle.ts/App.tsx missing React imports (useState, useRef, useEffect)`
- 5 min: `11 coding-projects: Vite 8 requires Node 20+`
- 1 min: `todo-app: @rolldown/binding-win32-x64-msvc is Windows-only`
- 1 min: `react-modal: click event listener with KeyboardEvent handler type mismatch`
- 1 min: `theme-switcher: unused Provider import with verbatimModuleSyntax`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

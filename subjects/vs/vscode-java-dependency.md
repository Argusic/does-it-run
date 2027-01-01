# vscode-java-dependency

**Verdict: runs.** Argusic Score 98 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/vscode-java-dependency, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/vscode-java-dependency

## Pinned environment

- Project commit: `5118bf7d0c885af515d989309d897db63c7444e6`
- Test commit: `5118bf7d0c885af515d989309d897db63c7444e6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 17.2 to 23.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 17.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/84074b46-2a18-40c7-a679-c6e3f5f21ea2) |
| 2 | pass | 96 | 21 | 23.9 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/500b37b4-8da4-4ef8-bc76-c02f49de109a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `mocha v12 is ESM-only, breaks CJS require() in compiled test suites`
- 1 min: `copy-webpack-plugin v14 uses Array.toSorted() not available in Node 18`
- 1 min: `serialize-javascript v7 fails under Node 18 webpack config loader context`
- 1 min: `No system JDK available`
- `Flaky test: invisible-suite Can execute command java.project.refreshLibraries correctly - TypeError reading 'nodeData' due to JDT LS not populating project tree before test queries it`

Attempt 2:

- 2 min: `mocha v12.0.3 is ESM-only but suite runner uses CommonJS require()`
- 2 min: `copy-webpack-plugin v14 uses Array.toSorted() requiring Node 20+, Node 18 fails`
- 5 min: `jar command not found for build artifact test`
- 3 min: `build-server fails without JAVA_HOME when JDK missing from system PATH`
- `Invisible-suite test flake (pre-existing): projectNode undefined in refreshLibraries test when suites share VS Code user-data-dir`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

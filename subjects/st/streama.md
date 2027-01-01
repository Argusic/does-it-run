# streama

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/streamaserver/streama, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/streama

## Pinned environment

- Project commit: `1fa79534ee09e25f2473cc4787b106996008a442`
- Test commit: `1fa79534ee09e25f2473cc4787b106996008a442`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 11.1 to 27.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 20 | 27.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3c85e617-de8c-4391-afa6-33940ef0e5df) |
| 2 | pass | 100 | 15 | 15.7 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/0e17f86e-9ffe-4512-89f9-e6954011508f) |
| 3 | pass | 100 | 2 | 11.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/918df4ae-9084-44ff-a1e3-64a1a880418a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `ZipHelper.groovy: bare 'File(...)' resolved to 'streama.File' domain class instead of java.io.File`
- 2 min: `ZipHelperSecuritySpec.groovy: 'File.createTempDir()' is a Guava method, not available`
- 3 min: `OpensubtitlesServiceSecuritySpec.groovy: 'File.createTempDir()' (Guava) and 'Mock(Object)' for settingsService , Mock(Object) can't dispatch getValueForName`

Attempt 2:

- 3 min: `No Java runtime available - JVM not found in PATH`
- 1 min: `Test spec ZipHelperSecuritySpec failed: File.createTempDir() resolved to streama.File domain class instead of java.io.File`
- 1 min: `Test spec OpensubtitlesServiceSecuritySpec failed: File.createTempDir() resolved to streama.File domain class`
- 1 min: `ZipHelper.groovy failed at runtime: new File() resolved to streama.File`
- 1 min: `OpensubtitlesServiceSecuritySpec: settingsService mocked as Object lacked getValueForName() method`
- 1 min: `App failed to start on second attempt: port 8080 held by stale java process`

Attempt 3:

- 2 min: `Java not installed in container`
- `40 of 59 tests fail due to test code bug: File.createTempDir() resolves to streama.File domain class instead of java.io.File in OpensubtitlesServiceSecuritySpec and ZipHelperSecuritySpec`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

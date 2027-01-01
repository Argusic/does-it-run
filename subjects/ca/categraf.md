# categraf

**Verdict: runs.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/flashcatcloud/categraf, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/categraf

## Pinned environment

- Project commit: `b601e6def87d7cc3bfb7c023fcc907ceba00ec48`
- Test commit: `b601e6def87d7cc3bfb7c023fcc907ceba00ec48`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 26.2 to 30.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 88 | 26 | 26.2 | 5 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/cb53e681-94c5-4d04-87b1-405d88e30c09) |
| 2 | pass | 84 | 30 | 30.2 | 5 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/edd8faea-7fce-4b58-a2e3-de494865830a) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `pkg/globpath tests failed - missing testdata files (log files) and incorrect expectations for doublestar v3 glob character class behavior`
- 12 min: `inputs/elasticsearch/collector tests failed - TestClusterHealth and TestHealthReport had mismatched expected/actual outputs`
- `config.TestHostIPRefreshDoesNotOverwriteReload - IPv6 loopback unavailable`
- `inputs/snmp_zabbix.TestAgentFamily - IPv6 loopback unavailable`
- `pkg/nvmlprovider - NVIDIA NVML shared library not found`

Attempt 2:

- 15 min: `pkg/globpath test: TestCompileAndMatch expected ** glob to match 7 items but only found 4 in testdata`
- `pkg/nvmlprovider test: undefined symbol nvmlErrorString - requires physical NVIDIA GPU with nvidia-ml library`
- `config TestHostIPRefreshDoesNotOverwriteReload: IPv6 not available in this container - test requires ::1 loopback`
- `inputs/elasticsearch/collector: golden file mismatch - expected spelling 'availabilty' but actual output has 'availability', plus missing active_shards_percent metric`
- `inputs/snmp_zabbix TestAgentFamily: IPv6 not available - dial udp6 [::1]:161 fails`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

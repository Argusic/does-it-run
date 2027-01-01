# robusta

**Verdict: runs with mocks.** Argusic Score 65.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/robusta-dev/robusta, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/robusta

## Pinned environment

- Project commit: `1207e8e2c34f853f807c75a3139ae94ebae3f2bb`
- Test commit: `1207e8e2c34f853f807c75a3139ae94ebae3f2bb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 1.1 to 12.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 4.5 | 12.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/c5edcd70-46cb-4041-864d-432c69b69eaf) |
| 2 | fail | 20 | n/a | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e1f687f4-e008-4552-bb08-ae856e895f4d) |
| 3 | pass with mocks | 85.33 | 15 | 5.6 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b0c76d6e-4f41-403a-9386-3c2f35270965) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Python version constraint too strict: pyproject.toml required >=3.10, <3.12 but only Python 3.12 is available in container`
- 0.5 min: `Missing dependency 'strenum' not listed in pyproject.toml, causing ModuleNotFoundError on import`
- 0.5 min: `get_all_namespace_data() in api_client_utils.py only caught ApiException but connection refused errors from urllib3 are not ApiException, causing test failures (17 scope_matching tests) and crash when no Kubernetes cluster is present`
- 0.5 min: `test_discovery_recovery_on_failure only patched kubernetes.client.CoreV1Api.list_node but discovery_process calls AppsV1Api.list_deployment_for_all_namespaces first, hitting real connection error`

Attempt 3:

- 5 min: `Python 3.12 in container but project requires <3.12`
- 3 min: `test_scope_matching.py 17 tests fail due to unpatched get_namespace_labels() calling k8s API`
- `test_k8s_utils.py needs a real Kubernetes cluster`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

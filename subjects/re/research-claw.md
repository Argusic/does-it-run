# research-claw

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nanoAgentTeam/research-claw, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/research-claw

## Pinned environment

- Project commit: `ce3a4acd65d81f5f7681a90df0bf4abab288cc7d`
- Test commit: `ce3a4acd65d81f5f7681a90df0bf4abab288cc7d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 5.4 to 7.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 7.3 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/e29f7cd9-d998-40d1-88ae-c9016296fd12) |
| 2 | pass with mocks | 92 | 6 | 5.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a7af3065-66f2-4fb4-94de-bf80dfa38689) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `test_default_max_tokens_is_capped_for_non_reasoning_models failed: max_tokens was None instead of 8192 (no default or clamping in OpenAIProvider)`
- `test_explicit_max_tokens_above_cap_is_clamped failed: max_tokens 20000 unclamped instead of 8192`
- 2 min: `test_custom_endpoint_prefers_protocol_over_model_name failed: LiteLLMProvider.__init__() got unexpected keyword argument 'provider_type'`
- `test_native_routing_prefers_protocol_over_model_name failed: same keyword argument issue`
- 1 min: `test_custom_endpoint_prefers_protocol_over_model_name: expected api_base url mismatch after base class normalization strips /v1`
- 1 min: `test_full_chain_with_parent_message failed: expected inbound_msg.channel 'feishu' but actual is 'im_feishu' (matching channel.name)`

Attempt 2:

- 2 min: `Externally managed Python environment blocks system-wide pip install`
- 1 min: `LiteLLM provider tests failed: provider_type param not accepted, api_base /v1 stripped by normalizer`
- 1 min: `Feishu channel integration test failed: channel name 'im_feishu' vs expected 'feishu'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.

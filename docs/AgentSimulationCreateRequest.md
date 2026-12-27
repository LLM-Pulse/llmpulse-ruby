# LLMPulse::AgentSimulationCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **goal_prompt** | **String** | Task goal for the simulated agent to accomplish on the site (max 1000 characters) |  |
| **target_url** | **String** | Public HTTP or HTTPS starting URL (defaults to the project website URL) | [optional] |
| **agent_profile** | **String** | Model tier and credit cost: fast (1), standard (5), frontier (20) | [optional] |
| **access_mode** | **String** | Execution mode: browser (isolated browser sandbox) or fetch (lightweight HTTP) | [optional] |
| **mode** | **String** | Branded or non-branded task framing | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentSimulationCreateRequest.new(
  project_id: null,
  goal_prompt: null,
  target_url: null,
  agent_profile: null,
  access_mode: null,
  mode: null
)
```


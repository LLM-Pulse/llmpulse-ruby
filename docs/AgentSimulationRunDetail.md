# LLMPulse::AgentSimulationRunDetail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **agent_profile** | **String** |  |  |
| **model** | **String** |  |  |
| **access_mode** | **String** |  |  |
| **mode** | **String** |  |  |
| **trigger** | **String** |  |  |
| **goal_prompt** | **String** |  |  |
| **target_url** | **String** |  |  |
| **status** | **String** |  |  |
| **outcome** | **String** |  | [optional] |
| **blocker_category** | **String** |  | [optional] |
| **credits_charged** | **Integer** |  |  |
| **credits_refunded** | **Boolean** |  |  |
| **steps_count** | **Integer** |  |  |
| **duration_ms** | **Integer** |  | [optional] |
| **summary** | **String** |  | [optional] |
| **winner_brand** | **String** |  | [optional] |
| **started_at** | **Time** |  | [optional] |
| **completed_at** | **Time** |  | [optional] |
| **created_at** | **Time** |  |  |
| **app_url** | **String** |  |  |
| **project_id** | **Integer** |  |  |
| **trace** | [**Array&lt;AgentSimulationStep&gt;**](AgentSimulationStep.md) |  |  |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentSimulationRunDetail.new(
  id: null,
  agent_profile: null,
  model: null,
  access_mode: null,
  mode: null,
  trigger: null,
  goal_prompt: null,
  target_url: null,
  status: null,
  outcome: null,
  blocker_category: null,
  credits_charged: null,
  credits_refunded: null,
  steps_count: null,
  duration_ms: null,
  summary: null,
  winner_brand: null,
  started_at: null,
  completed_at: null,
  created_at: null,
  app_url: null,
  project_id: null,
  trace: null,
  request_id: null
)
```


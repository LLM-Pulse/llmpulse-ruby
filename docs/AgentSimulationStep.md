# LLMPulse::AgentSimulationStep

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **step** | **Integer** |  |  |
| **timestamp** | **Time** |  | [optional] |
| **action** | **String** |  |  |
| **url** | **String** |  | [optional] |
| **page_title** | **String** |  | [optional] |
| **http_status** | **Integer** |  | [optional] |
| **reasoning** | **String** |  | [optional] |
| **blocker** | **String** |  | [optional] |
| **console_errors_count** | **Integer** |  |  |
| **duration_ms** | **Integer** |  | [optional] |
| **has_screenshot** | **Boolean** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentSimulationStep.new(
  step: null,
  timestamp: null,
  action: null,
  url: null,
  page_title: null,
  http_status: null,
  reasoning: null,
  blocker: null,
  console_errors_count: null,
  duration_ms: null,
  has_screenshot: null
)
```


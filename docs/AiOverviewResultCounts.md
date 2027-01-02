# LLMPulse::AiOverviewResultCounts

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_responses** | **Integer** | Completed AI Overview runs in the window, whether or not Google showed an AI Overview |  |
| **responses_with_results** | **Integer** | Runs that returned an AI Overview |  |
| **result_rate** | **Float** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AiOverviewResultCounts.new(
  total_responses: null,
  responses_with_results: null,
  result_rate: null
)
```


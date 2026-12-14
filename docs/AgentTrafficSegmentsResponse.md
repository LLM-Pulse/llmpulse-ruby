# LLMPulse::AgentTrafficSegmentsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **from** | **Date** |  | [optional] |
| **to** | **Date** |  | [optional] |
| **tier** | **String** |  | [optional] |
| **clamped** | **Boolean** |  | [optional] |
| **dimension** | [**AgentTrafficSegmentsDimension**](AgentTrafficSegmentsDimension.md) |  | [optional] |
| **totals** | [**AgentTrafficTotals**](AgentTrafficTotals.md) |  | [optional] |
| **unique_url_count** | **Integer** |  | [optional] |
| **data** | [**Array&lt;AgentTrafficSegmentSummary&gt;**](AgentTrafficSegmentSummary.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficSegmentsResponse.new(
  project_id: null,
  from: null,
  to: null,
  tier: null,
  clamped: null,
  dimension: null,
  totals: null,
  unique_url_count: null,
  data: null,
  request_id: null
)
```


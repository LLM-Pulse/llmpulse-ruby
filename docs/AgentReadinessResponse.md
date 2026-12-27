# LLMPulse::AgentReadinessResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **scan_id** | **String** |  | [optional] |
| **domain** | **String** |  | [optional] |
| **status** | **String** |  |  |
| **trigger** | **String** |  | [optional] |
| **level** | **Integer** |  | [optional] |
| **level_key** | **String** |  | [optional] |
| **next_level** | **Integer** |  | [optional] |
| **next_level_key** | **String** |  | [optional] |
| **overall_score** | **Integer** |  | [optional] |
| **grade** | **String** |  | [optional] |
| **blocking_check_ids** | **Array&lt;String&gt;** |  |  |
| **pages_count** | **Integer** |  |  |
| **failing_pages_count** | **Integer** |  |  |
| **summary** | [**AgentReadinessResponseSummary**](AgentReadinessResponseSummary.md) |  |  |
| **levels** | [**Array&lt;AgentReadinessLevelSummary&gt;**](AgentReadinessLevelSummary.md) |  |  |
| **edge_mismatches_count** | **Integer** |  |  |
| **checks** | [**Array&lt;AgentReadinessCheck&gt;**](AgentReadinessCheck.md) |  |  |
| **completed_at** | **Time** |  | [optional] |
| **app_url** | **String** |  |  |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentReadinessResponse.new(
  project_id: null,
  scan_id: null,
  domain: null,
  status: null,
  trigger: null,
  level: null,
  level_key: null,
  next_level: null,
  next_level_key: null,
  overall_score: null,
  grade: null,
  blocking_check_ids: null,
  pages_count: null,
  failing_pages_count: null,
  summary: null,
  levels: null,
  edge_mismatches_count: null,
  checks: null,
  completed_at: null,
  app_url: null,
  request_id: null
)
```


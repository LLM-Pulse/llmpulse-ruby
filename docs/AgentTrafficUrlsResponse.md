# LLMPulse::AgentTrafficUrlsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **from** | **Date** |  | [optional] |
| **to** | **Date** |  | [optional] |
| **view** | **String** |  | [optional] |
| **tier** | **String** |  | [optional] |
| **clamped** | **Boolean** |  | [optional] |
| **dimension** | **String** |  | [optional] |
| **segment** | **String** |  | [optional] |
| **sort** | **String** |  | [optional] |
| **sort_dir** | **String** |  | [optional] |
| **page** | **Integer** |  | [optional] |
| **per_page** | **Integer** |  | [optional] |
| **total** | **Integer** |  | [optional] |
| **unique_url_count** | **Integer** |  | [optional] |
| **totals** | [**AgentTrafficTotals**](AgentTrafficTotals.md) |  | [optional] |
| **facets** | [**AgentTrafficUrlsFacets**](AgentTrafficUrlsFacets.md) |  | [optional] |
| **data** | [**Array&lt;AgentTrafficUrlRow&gt;**](AgentTrafficUrlRow.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficUrlsResponse.new(
  project_id: null,
  from: null,
  to: null,
  view: null,
  tier: null,
  clamped: null,
  dimension: null,
  segment: null,
  sort: null,
  sort_dir: null,
  page: null,
  per_page: null,
  total: null,
  unique_url_count: null,
  totals: null,
  facets: null,
  data: null,
  request_id: null
)
```


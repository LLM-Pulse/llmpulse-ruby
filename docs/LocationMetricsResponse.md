# LLMPulse::LocationMetricsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **from** | **Time** |  | [optional] |
| **to** | **Time** |  | [optional] |
| **filters** | [**MetricsFiltersEcho**](MetricsFiltersEcho.md) |  | [optional] |
| **kpis** | [**LocationMetricsKpis**](LocationMetricsKpis.md) |  | [optional] |
| **data** | [**Array&lt;LocationMetricsItem&gt;**](LocationMetricsItem.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::LocationMetricsResponse.new(
  project_id: null,
  from: null,
  to: null,
  filters: null,
  kpis: null,
  data: null,
  request_id: null
)
```


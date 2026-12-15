# LLMPulse::FactCheckFactsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **enabled** | **Boolean** |  |  |
| **fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] |
| **filters** | [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional] |
| **max_facts** | **Integer** |  | [optional] |
| **facts_status** | **String** |  | [optional] |
| **facts_refreshed_at** | **Time** |  | [optional] |
| **total** | **Integer** |  |  |
| **data** | [**Array&lt;FactCheckFact&gt;**](FactCheckFact.md) |  |  |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckFactsResponse.new(
  project_id: null,
  enabled: null,
  fact_sheet: null,
  filters: null,
  max_facts: null,
  facts_status: null,
  facts_refreshed_at: null,
  total: null,
  data: null,
  request_id: null
)
```


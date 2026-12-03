# LLMPulse::FactCheckFactsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **enabled** | **Boolean** | Fact Check is on for the project. When false data is empty. |  |
| **fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] |
| **filters** | [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional] |
| **max_facts** | **Integer** | The most facts that can be active at once | [optional] |
| **facts_status** | **String** | idle, building, ready or failed, as in GET /fact_check/summary; null while Fact Check is off and for a fact sheet | [optional] |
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


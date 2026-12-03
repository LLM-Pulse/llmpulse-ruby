# LLMPulse::FactCheckSheetsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **enabled** | **Boolean** | Fact Check is on for the project. When false data is empty. |  |
| **filters** | [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional] |
| **page** | **Integer** |  | [optional] |
| **per_page** | **Integer** |  | [optional] |
| **total** | **Integer** |  |  |
| **data** | [**Array&lt;FactCheckSheet&gt;**](FactCheckSheet.md) |  |  |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckSheetsResponse.new(
  project_id: null,
  enabled: null,
  filters: null,
  page: null,
  per_page: null,
  total: null,
  data: null,
  request_id: null
)
```


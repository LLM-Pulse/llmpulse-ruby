# LLMPulse::FactCheckFindingsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **enabled** | **Boolean** |  |  |
| **run_id** | **Integer** |  | [optional] |
| **filters** | [**FactCheckFindingsResponseFilters**](FactCheckFindingsResponseFilters.md) |  | [optional] |
| **page** | **Integer** |  | [optional] |
| **per_page** | **Integer** |  | [optional] |
| **total** | **Integer** |  |  |
| **data** | [**Array&lt;FactCheckFindingsResponseDataInner&gt;**](FactCheckFindingsResponseDataInner.md) |  |  |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckFindingsResponse.new(
  project_id: null,
  enabled: null,
  run_id: null,
  filters: null,
  page: null,
  per_page: null,
  total: null,
  data: null,
  request_id: null
)
```


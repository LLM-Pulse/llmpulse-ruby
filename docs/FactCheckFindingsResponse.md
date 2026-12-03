# LLMPulse::FactCheckFindingsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **enabled** | **Boolean** | Fact Check is on for the project. When false data is empty. |  |
| **from** | **Date** |  | [optional] |
| **to** | **Date** |  | [optional] |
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
  from: null,
  to: null,
  filters: null,
  page: null,
  per_page: null,
  total: null,
  data: null,
  request_id: null
)
```


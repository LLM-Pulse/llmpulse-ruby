# LLMPulse::FactCheckRunsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **quota** | [**FactCheckQuota**](FactCheckQuota.md) |  | [optional] |
| **filters** | [**FactCheckRunsResponseFilters**](FactCheckRunsResponseFilters.md) |  | [optional] |
| **page** | **Integer** |  | [optional] |
| **per_page** | **Integer** |  | [optional] |
| **total** | **Integer** |  |  |
| **data** | [**Array&lt;FactCheckRun&gt;**](FactCheckRun.md) |  |  |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckRunsResponse.new(
  project_id: null,
  quota: null,
  filters: null,
  page: null,
  per_page: null,
  total: null,
  data: null,
  request_id: null
)
```


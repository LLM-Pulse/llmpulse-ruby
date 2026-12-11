# LLMPulse::GetOnDemandBatchResults200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **batch_id** | **Integer** |  |  |
| **batch_status** | **String** |  |  |
| **page** | **Integer** |  |  |
| **per_page** | **Integer** |  |  |
| **total** | **Integer** |  |  |
| **data** | [**Array&lt;OnDemandItem&gt;**](OnDemandItem.md) |  |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::GetOnDemandBatchResults200Response.new(
  batch_id: null,
  batch_status: null,
  page: null,
  per_page: null,
  total: null,
  data: null,
  request_id: null
)
```


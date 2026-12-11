# LLMPulse::ListOnDemandBatches200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** |  |  |
| **per_page** | **Integer** |  |  |
| **total** | **Integer** |  |  |
| **data** | [**Array&lt;OnDemandBatch&gt;**](OnDemandBatch.md) |  |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::ListOnDemandBatches200Response.new(
  page: null,
  per_page: null,
  total: null,
  data: null,
  request_id: null
)
```


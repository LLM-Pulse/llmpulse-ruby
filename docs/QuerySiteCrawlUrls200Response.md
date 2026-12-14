# LLMPulse::QuerySiteCrawlUrls200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  |  |
| **total** | **Integer** |  |  |
| **limit** | **Integer** |  | [optional] |
| **offset** | **Integer** |  | [optional] |
| **query_ms** | **Integer** |  | [optional] |
| **compiled_filters** | **Array&lt;Object&gt;** |  | [optional] |
| **data** | **Array&lt;Object&gt;** |  |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::QuerySiteCrawlUrls200Response.new(
  project_id: null,
  run_id: null,
  total: null,
  limit: null,
  offset: null,
  query_ms: null,
  compiled_filters: null,
  data: null,
  request_id: null
)
```


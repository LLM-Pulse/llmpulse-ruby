# LLMPulse::GetSiteCrawlInlinks200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  |  |
| **total** | **Integer** |  |  |
| **total_inlinks_unique** | **Integer** |  | [optional] |
| **is_capped_sample** | **Boolean** |  | [optional] |
| **data** | **Array&lt;Object&gt;** |  |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::GetSiteCrawlInlinks200Response.new(
  project_id: null,
  run_id: null,
  total: null,
  total_inlinks_unique: null,
  is_capped_sample: null,
  data: null,
  request_id: null
)
```


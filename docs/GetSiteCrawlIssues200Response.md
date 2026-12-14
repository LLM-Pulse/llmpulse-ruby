# LLMPulse::GetSiteCrawlIssues200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  |  |
| **compare_run_id** | **Integer** |  | [optional] |
| **total** | **Integer** |  |  |
| **data** | **Array&lt;Object&gt;** |  |  |
| **urls** | **Array&lt;Object&gt;** |  | [optional] |
| **total_urls** | **Integer** |  | [optional] |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::GetSiteCrawlIssues200Response.new(
  project_id: null,
  run_id: null,
  compare_run_id: null,
  total: null,
  data: null,
  urls: null,
  total_urls: null,
  request_id: null
)
```


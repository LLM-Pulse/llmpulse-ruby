# LLMPulse::GetSiteCrawlLogsJoin200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  |  |
| **has_logs** | **Boolean** |  | [optional] |
| **kpis** | **Object** |  | [optional] |
| **quadrants** | **Object** |  | [optional] |
| **bot_waste** | **Array&lt;Object&gt;** |  | [optional] |
| **top_waste_urls** | **Array&lt;Object&gt;** |  | [optional] |
| **top_orphan_urls** | **Array&lt;Object&gt;** |  | [optional] |
| **query_ms** | **Integer** |  | [optional] |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::GetSiteCrawlLogsJoin200Response.new(
  project_id: null,
  run_id: null,
  has_logs: null,
  kpis: null,
  quadrants: null,
  bot_waste: null,
  top_waste_urls: null,
  top_orphan_urls: null,
  query_ms: null,
  request_id: null
)
```


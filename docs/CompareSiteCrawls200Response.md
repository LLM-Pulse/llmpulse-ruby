# LLMPulse::CompareSiteCrawls200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  |  |
| **base_run_id** | **Integer** |  |  |
| **summary** | **Object** |  | [optional] |
| **deltas** | **Object** |  | [optional] |
| **transitions** | **Array&lt;Object&gt;** |  | [optional] |
| **status_transitions** | **Array&lt;Object&gt;** |  | [optional] |
| **new_urls** | **Array&lt;Object&gt;** |  | [optional] |
| **removed_urls** | **Array&lt;Object&gt;** |  | [optional] |
| **robots_diff** | **Object** |  | [optional] |
| **query_ms** | **Float** |  | [optional] |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::CompareSiteCrawls200Response.new(
  project_id: null,
  run_id: null,
  base_run_id: null,
  summary: null,
  deltas: null,
  transitions: null,
  status_transitions: null,
  new_urls: null,
  removed_urls: null,
  robots_diff: null,
  query_ms: null,
  request_id: null
)
```


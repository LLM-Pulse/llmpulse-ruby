# LLMPulse::GetSiteCrawlStructure200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  |  |
| **section** | **String** |  |  |
| **summary** | **Object** |  | [optional] |
| **robots_diff** | **Object** |  | [optional] |
| **languages** | **Array&lt;Object&gt;** |  | [optional] |
| **near_clusters** | **Array&lt;Object&gt;** |  | [optional] |
| **sampled_items** | **Array&lt;Object&gt;** |  | [optional] |
| **total** | **Integer** |  |  |
| **data** | **Array&lt;Object&gt;** |  |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::GetSiteCrawlStructure200Response.new(
  project_id: null,
  run_id: null,
  section: null,
  summary: null,
  robots_diff: null,
  languages: null,
  near_clusters: null,
  sampled_items: null,
  total: null,
  data: null,
  request_id: null
)
```


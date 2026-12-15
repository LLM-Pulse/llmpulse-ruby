# LLMPulse::QuerySiteCrawlUrlsRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **filter_groups** | **Array&lt;Array&lt;Object&gt;&gt;** |  | [optional] |
| **preset** | **String** |  | [optional] |
| **issue_code** | **String** |  | [optional] |
| **nl_query** | **String** |  | [optional] |
| **search** | **String** |  | [optional] |
| **dimension_id** | **Integer** |  | [optional] |
| **segment** | **String** |  | [optional] |
| **select** | **Array&lt;String&gt;** |  | [optional] |
| **sort** | **String** |  | [optional] |
| **direction** | **String** |  | [optional] |
| **limit** | **Integer** |  | [optional][default to 50] |
| **offset** | **Integer** |  | [optional][default to 0] |
| **logs_days** | **Integer** |  | [optional][default to 30] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::QuerySiteCrawlUrlsRequest.new(
  project_id: null,
  filter_groups: null,
  preset: null,
  issue_code: null,
  nl_query: null,
  search: null,
  dimension_id: null,
  segment: null,
  select: null,
  sort: null,
  direction: null,
  limit: null,
  offset: null,
  logs_days: null
)
```


# LLMPulse::QuerySearchConsoleRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **property** | **String** | Optional single Search Console property id from GET /search_console/properties (omit for primary). | [optional] |
| **query** | **Object** | Google Search Analytics API v1 searchAnalytics.query JSON body (see GET /search_console/schema). Deliberately untyped so generated clients accept native camelCase objects. |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::QuerySearchConsoleRequest.new(
  project_id: null,
  property: null,
  query: null
)
```


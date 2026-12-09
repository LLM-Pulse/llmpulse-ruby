# LLMPulse::SearchConsoleQueryResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **property** | [**SearchConsoleQueryResponseProperty**](SearchConsoleQueryResponseProperty.md) |  | [optional] |
| **query** | **Hash&lt;String, Object&gt;** |  | [optional] |
| **cached** | **Boolean** |  | [optional] |
| **fetched_at** | **Time** |  | [optional] |
| **response_aggregation_type** | **String** |  | [optional] |
| **metadata** | [**SearchConsoleQueryResponseMetadata**](SearchConsoleQueryResponseMetadata.md) |  | [optional] |
| **columns** | [**Array&lt;SearchConsoleQueryResponseColumnsInner&gt;**](SearchConsoleQueryResponseColumnsInner.md) |  | [optional] |
| **rows** | [**Array&lt;SearchConsoleQueryResponseRowsInner&gt;**](SearchConsoleQueryResponseRowsInner.md) |  | [optional] |
| **row_count** | **Integer** |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::SearchConsoleQueryResponse.new(
  project_id: null,
  property: null,
  query: null,
  cached: null,
  fetched_at: null,
  response_aggregation_type: null,
  metadata: null,
  columns: null,
  rows: null,
  row_count: null,
  request_id: null
)
```


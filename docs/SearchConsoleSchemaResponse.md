# LLMPulse::SearchConsoleSchemaResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **provider** | **String** |  | [optional] |
| **docs_url** | **String** |  | [optional] |
| **properties** | [**Array&lt;SearchConsoleSchemaResponsePropertiesInner&gt;**](SearchConsoleSchemaResponsePropertiesInner.md) |  | [optional] |
| **query_language** | **String** |  | [optional] |
| **allowed_fields** | **Array&lt;String&gt;** |  | [optional] |
| **types** | **Array&lt;String&gt;** |  | [optional] |
| **scopes** | **Array&lt;String&gt;** |  | [optional] |
| **dimensions** | **Array&lt;String&gt;** |  | [optional] |
| **filter_operators** | **Array&lt;String&gt;** |  | [optional] |
| **aggregation_types** | **Array&lt;String&gt;** |  | [optional] |
| **data_states** | **Array&lt;String&gt;** |  | [optional] |
| **rules** | **Array&lt;String&gt;** |  | [optional] |
| **examples** | [**Array&lt;SearchConsoleSchemaResponseExamplesInner&gt;**](SearchConsoleSchemaResponseExamplesInner.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::SearchConsoleSchemaResponse.new(
  project_id: null,
  provider: null,
  docs_url: null,
  properties: null,
  query_language: null,
  allowed_fields: null,
  types: null,
  scopes: null,
  dimensions: null,
  filter_operators: null,
  aggregation_types: null,
  data_states: null,
  rules: null,
  examples: null,
  request_id: null
)
```


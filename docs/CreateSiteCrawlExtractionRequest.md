# LLMPulse::CreateSiteCrawlExtractionRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **name** | **String** |  |  |
| **slug** | **String** |  | [optional] |
| **extractor_type** | **String** |  |  |
| **expression** | **String** |  |  |
| **attribute_name** | **String** |  | [optional] |
| **group_index** | **Integer** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::CreateSiteCrawlExtractionRequest.new(
  project_id: null,
  name: null,
  slug: null,
  extractor_type: null,
  expression: null,
  attribute_name: null,
  group_index: null
)
```


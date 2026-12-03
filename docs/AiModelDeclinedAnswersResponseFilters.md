# LLMPulse::AiModelDeclinedAnswersResponseFilters

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **model** | **String** |  | [optional] |
| **country_code** | **String** | Comma-separated country codes | [optional] |
| **location_id** | **String** | Comma-separated location ids or none | [optional] |
| **language_code** | **String** | Comma-separated language codes | [optional] |
| **collection_id** | **String** | Comma-separated collection ids | [optional] |
| **prompt_type** | **String** | Comma-separated prompt types | [optional] |
| **brand_kind** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AiModelDeclinedAnswersResponseFilters.new(
  model: null,
  country_code: null,
  location_id: null,
  language_code: null,
  collection_id: null,
  prompt_type: null,
  brand_kind: null
)
```


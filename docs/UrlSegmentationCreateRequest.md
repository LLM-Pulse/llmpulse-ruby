# LLMPulse::UrlSegmentationCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **name** | **String** |  |  |
| **slug** | **String** |  | [optional] |
| **strip_www** | **Boolean** |  | [optional][default to true] |
| **other_label** | **String** |  | [optional] |
| **rules** | [**Array&lt;UrlSegmentationRule&gt;**](UrlSegmentationRule.md) |  | [optional] |
| **dsl_source** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationCreateRequest.new(
  project_id: null,
  name: null,
  slug: null,
  strip_www: null,
  other_label: null,
  rules: null,
  dsl_source: null
)
```


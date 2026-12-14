# LLMPulse::UrlSegmentationPreviewRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **rules** | [**Array&lt;UrlSegmentationRule&gt;**](UrlSegmentationRule.md) |  | [optional] |
| **dsl_source** | **String** |  | [optional] |
| **strip_www** | **Boolean** |  | [optional][default to true] |
| **other_label** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationPreviewRequest.new(
  project_id: null,
  rules: null,
  dsl_source: null,
  strip_www: null,
  other_label: null
)
```


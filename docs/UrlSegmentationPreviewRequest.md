# LLMPulse::UrlSegmentationPreviewRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **rules** | [**Array&lt;UrlSegmentationRule&gt;**](UrlSegmentationRule.md) |  | [optional] |
| **dsl_source** | **String** |  | [optional] |
| **strip_www** | **Boolean** |  | [optional][default to true] |
| **other_label** | **String** |  | [optional] |
| **suggest_unmatched** | **Boolean** | When true, generates validated additive AI rule suggestions covering unmatched URLs while keeping existing rules intact. They use the monthly LLM Pulse Agent allowance of the account. | [optional][default to false] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationPreviewRequest.new(
  project_id: null,
  rules: null,
  dsl_source: null,
  strip_www: null,
  other_label: null,
  suggest_unmatched: null
)
```


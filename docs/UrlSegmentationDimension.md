# LLMPulse::UrlSegmentationDimension

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  | [optional] |
| **name** | **String** |  | [optional] |
| **slug** | **String** |  | [optional] |
| **scope** | **String** |  | [optional] |
| **strip_www** | **Boolean** |  | [optional] |
| **other_label** | **String** |  | [optional] |
| **rules** | [**Array&lt;UrlSegmentationRule&gt;**](UrlSegmentationRule.md) |  | [optional] |
| **dsl_source** | **String** |  | [optional] |
| **version** | **Integer** |  | [optional] |
| **rule_count** | **Integer** |  | [optional] |
| **position** | **Integer** |  | [optional] |
| **created_at** | **Time** |  | [optional] |
| **updated_at** | **Time** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationDimension.new(
  id: null,
  name: null,
  slug: null,
  scope: null,
  strip_www: null,
  other_label: null,
  rules: null,
  dsl_source: null,
  version: null,
  rule_count: null,
  position: null,
  created_at: null,
  updated_at: null
)
```


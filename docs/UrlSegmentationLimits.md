# LLMPulse::UrlSegmentationLimits

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **max_dimensions** | **Integer** |  | [optional] |
| **max_rules** | **Integer** |  | [optional] |
| **used_dimensions** | **Integer** |  | [optional] |
| **remaining_dimensions** | **Integer** |  | [optional] |
| **multiple_dimensions_allowed** | **Boolean** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationLimits.new(
  max_dimensions: null,
  max_rules: null,
  used_dimensions: null,
  remaining_dimensions: null,
  multiple_dimensions_allowed: null
)
```


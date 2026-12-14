# LLMPulse::UrlSegmentationCondition

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **field** | **String** |  |  |
| **op** | **String** |  |  |
| **value** | **Object** | String literal/regex pattern, or non-negative integer when field is depth. Deliberately untyped so generated clients accept either shape. |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationCondition.new(
  field: null,
  op: null,
  value: null
)
```


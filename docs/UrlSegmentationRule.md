# LLMPulse::UrlSegmentationRule

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  |  |
| **slug** | **String** |  | [optional] |
| **color** | **String** |  | [optional] |
| **clauses** | **Array&lt;Array&lt;UrlSegmentationCondition&gt;&gt;** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationRule.new(
  name: null,
  slug: null,
  color: null,
  clauses: null
)
```


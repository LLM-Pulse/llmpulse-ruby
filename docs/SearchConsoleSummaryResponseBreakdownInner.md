# LLMPulse::SearchConsoleSummaryResponseBreakdownInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **value** | **String** |  | [optional] |
| **impressions** | **Integer** |  | [optional] |
| **clicks** | **Integer** |  | [optional] |
| **ctr** | **Float** | 0..1 fraction | [optional] |
| **position** | **Float** | Impression-weighted average position (null when Google omits position) | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::SearchConsoleSummaryResponseBreakdownInner.new(
  value: null,
  impressions: null,
  clicks: null,
  ctr: null,
  position: null
)
```


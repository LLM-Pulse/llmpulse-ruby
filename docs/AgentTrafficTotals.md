# LLMPulse::AgentTrafficTotals

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **requests** | **Integer** |  | [optional] |
| **errors** | **Integer** |  | [optional] |
| **bytes** | **Integer** |  | [optional] |
| **avg_ttfb_ms** | **Integer** |  | [optional] |
| **verified_requests** | **Integer** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficTotals.new(
  requests: null,
  errors: null,
  bytes: null,
  avg_ttfb_ms: null,
  verified_requests: null
)
```


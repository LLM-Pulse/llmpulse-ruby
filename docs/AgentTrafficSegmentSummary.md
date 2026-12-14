# LLMPulse::AgentTrafficSegmentSummary

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  | [optional] |
| **name** | **String** |  | [optional] |
| **color** | **String** |  | [optional] |
| **is_other** | **Boolean** |  | [optional] |
| **requests** | **Integer** |  | [optional] |
| **unique_urls** | **Integer** |  | [optional] |
| **errors** | **Integer** |  | [optional] |
| **bytes** | **Integer** |  | [optional] |
| **avg_ttfb_ms** | **Integer** |  | [optional] |
| **share_pct** | **Float** |  | [optional] |
| **url_share_pct** | **Float** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficSegmentSummary.new(
  slug: null,
  name: null,
  color: null,
  is_other: null,
  requests: null,
  unique_urls: null,
  errors: null,
  bytes: null,
  avg_ttfb_ms: null,
  share_pct: null,
  url_share_pct: null
)
```


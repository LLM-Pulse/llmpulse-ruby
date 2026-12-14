# LLMPulse::AgentTrafficUrlRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **host** | **String** |  | [optional] |
| **path** | **String** |  | [optional] |
| **day** | **Date** |  | [optional] |
| **segment** | **String** |  | [optional] |
| **segment_name** | **String** |  | [optional] |
| **requests** | **Integer** |  | [optional] |
| **bytes** | **Integer** |  | [optional] |
| **status_2xx** | **Integer** |  | [optional] |
| **status_3xx** | **Integer** |  | [optional] |
| **status_4xx** | **Integer** |  | [optional] |
| **status_5xx** | **Integer** |  | [optional] |
| **errors** | **Integer** |  | [optional] |
| **first_seen** | **Date** |  | [optional] |
| **last_seen** | **Date** |  | [optional] |
| **avg_ttfb_ms** | **Integer** |  | [optional] |
| **verified_requests** | **Integer** |  | [optional] |
| **active_page** | **Boolean** |  | [optional] |
| **bots** | [**Array&lt;AgentTrafficUrlBotCount&gt;**](AgentTrafficUrlBotCount.md) |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficUrlRow.new(
  host: null,
  path: null,
  day: null,
  segment: null,
  segment_name: null,
  requests: null,
  bytes: null,
  status_2xx: null,
  status_3xx: null,
  status_4xx: null,
  status_5xx: null,
  errors: null,
  first_seen: null,
  last_seen: null,
  avg_ttfb_ms: null,
  verified_requests: null,
  active_page: null,
  bots: null
)
```


# LLMPulse::AgentTrafficDiagnosticsResponseWasteScorecard

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_requests** | **Integer** |  | [optional] |
| **healthy_2xx** | **Integer** |  | [optional] |
| **redirects_3xx** | **Integer** |  | [optional] |
| **client_errors_4xx** | **Integer** |  | [optional] |
| **server_errors_5xx** | **Integer** |  | [optional] |
| **waste_requests** | **Integer** |  | [optional] |
| **waste_pct** | **Float** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficDiagnosticsResponseWasteScorecard.new(
  total_requests: null,
  healthy_2xx: null,
  redirects_3xx: null,
  client_errors_4xx: null,
  server_errors_5xx: null,
  waste_requests: null,
  waste_pct: null
)
```


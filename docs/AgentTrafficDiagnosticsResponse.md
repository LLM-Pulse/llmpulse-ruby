# LLMPulse::AgentTrafficDiagnosticsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **from** | **Date** |  | [optional] |
| **to** | **Date** |  | [optional] |
| **tier** | **String** |  | [optional] |
| **clamped** | **Boolean** |  | [optional] |
| **waste_scorecard** | [**AgentTrafficDiagnosticsResponseWasteScorecard**](AgentTrafficDiagnosticsResponseWasteScorecard.md) |  | [optional] |
| **status_codes** | [**Array&lt;AgentTrafficDiagnosticsResponseStatusCodesInner&gt;**](AgentTrafficDiagnosticsResponseStatusCodesInner.md) |  | [optional] |
| **verification_methods** | [**Array&lt;AgentTrafficDiagnosticsResponseVerificationMethodsInner&gt;**](AgentTrafficDiagnosticsResponseVerificationMethodsInner.md) |  | [optional] |
| **ttfb_distribution** | [**Array&lt;AgentTrafficDiagnosticsResponseTtfbDistributionInner&gt;**](AgentTrafficDiagnosticsResponseTtfbDistributionInner.md) |  | [optional] |
| **content_types** | [**Array&lt;AgentTrafficDiagnosticsResponseContentTypesInner&gt;**](AgentTrafficDiagnosticsResponseContentTypesInner.md) |  | [optional] |
| **cache_statuses** | [**Array&lt;AgentTrafficDiagnosticsResponseCacheStatusesInner&gt;**](AgentTrafficDiagnosticsResponseCacheStatusesInner.md) |  | [optional] |
| **http_methods** | [**Array&lt;AgentTrafficDiagnosticsResponseHttpMethodsInner&gt;**](AgentTrafficDiagnosticsResponseHttpMethodsInner.md) |  | [optional] |
| **top_slow_urls** | [**Array&lt;AgentTrafficDiagnosticsResponseTopSlowUrlsInner&gt;**](AgentTrafficDiagnosticsResponseTopSlowUrlsInner.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficDiagnosticsResponse.new(
  project_id: null,
  from: null,
  to: null,
  tier: null,
  clamped: null,
  waste_scorecard: null,
  status_codes: null,
  verification_methods: null,
  ttfb_distribution: null,
  content_types: null,
  cache_statuses: null,
  http_methods: null,
  top_slow_urls: null,
  request_id: null
)
```


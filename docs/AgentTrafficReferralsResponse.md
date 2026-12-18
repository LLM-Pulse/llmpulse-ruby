# LLMPulse::AgentTrafficReferralsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **from** | **Date** |  | [optional] |
| **to** | **Date** |  | [optional] |
| **tier** | **String** |  | [optional] |
| **clamped** | **Boolean** |  | [optional] |
| **totals** | [**AgentTrafficReferralsResponseTotals**](AgentTrafficReferralsResponseTotals.md) |  | [optional] |
| **data** | [**Array&lt;AgentTrafficReferralOperator&gt;**](AgentTrafficReferralOperator.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficReferralsResponse.new(
  project_id: null,
  from: null,
  to: null,
  tier: null,
  clamped: null,
  totals: null,
  data: null,
  request_id: null
)
```


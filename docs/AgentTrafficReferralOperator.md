# LLMPulse::AgentTrafficReferralOperator

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **operator** | **String** |  | [optional] |
| **bot_requests** | **Integer** |  | [optional] |
| **human_referrals** | **Integer** |  | [optional] |
| **ratio_bot_to_human** | **Float** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficReferralOperator.new(
  operator: null,
  bot_requests: null,
  human_referrals: null,
  ratio_bot_to_human: null
)
```


# LLMPulse::FactCheckQuota

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **used** | **Integer** |  |  |
| **limit** | **Integer** |  | [optional] |
| **remaining** | **Integer** |  | [optional] |
| **unlimited** | **Boolean** |  |  |
| **resets_on** | **Date** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckQuota.new(
  used: null,
  limit: null,
  remaining: null,
  unlimited: null,
  resets_on: null
)
```


# LLMPulse::FactCheckDiffSummary

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **previous_run_id** | **Integer** |  |  |
| **accuracy_delta** | **Float** |  | [optional] |
| **new** | **Integer** |  |  |
| **persists** | **Integer** |  |  |
| **resolved** | **Integer** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckDiffSummary.new(
  previous_run_id: null,
  accuracy_delta: null,
  new: null,
  persists: null,
  resolved: null
)
```


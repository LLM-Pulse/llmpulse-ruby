# LLMPulse::FactCheckFindingResponseAllOfExamples

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **answer_id** | **Integer** |  | [optional] |
| **prompt_id** | **Integer** |  | [optional] |
| **prompt** | **String** |  | [optional] |
| **model** | **String** |  | [optional] |
| **executed_at** | **Time** |  | [optional] |
| **claim** | **String** |  | [optional] |
| **quote** | **String** | The words of the answer | [optional] |
| **app_url** | **String** | The answer in the app | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckFindingResponseAllOfExamples.new(
  answer_id: null,
  prompt_id: null,
  prompt: null,
  model: null,
  executed_at: null,
  claim: null,
  quote: null,
  app_url: null
)
```


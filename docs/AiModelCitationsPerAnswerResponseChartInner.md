# LLMPulse::AiModelCitationsPerAnswerResponseChartInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **answers** | **Integer** | Finished answers with a result |  |
| **average_citations** | **Float** | Cited URLs per answer, background sources included |  |
| **no_citations_rate** | **Float** |  |  |
| **more_than_5_rate** | **Float** |  |  |
| **more_than_10_rate** | **Float** |  |  |
| **date** | **Date** | First day of the tracking period |  |
| **model** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AiModelCitationsPerAnswerResponseChartInner.new(
  answers: null,
  average_citations: null,
  no_citations_rate: null,
  more_than_5_rate: null,
  more_than_10_rate: null,
  date: null,
  model: null
)
```


# LLMPulse::AiModelCitationsPerAnswerResponseByModelInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **answers** | **Integer** | Finished answers with a result |  |
| **average_citations** | **Float** | Cited URLs per answer, background sources included |  |
| **no_citations_rate** | **Float** |  |  |
| **more_than_5_rate** | **Float** |  |  |
| **more_than_10_rate** | **Float** |  |  |
| **citations** | **Integer** | URLs cited in the answers, background sources included; a URL counts once per answer |  |
| **visible_citations** | **Integer** | The part of citations the answers show, without background sources |  |
| **average_visible_citations** | **Float** | Visible citations per answer |  |
| **no_citations** | **Integer** | Answers that cite no URL |  |
| **more_than_5** | **Integer** | Answers that cite more than 5 URLs |  |
| **more_than_10** | **Integer** | Answers that cite more than 10 URLs |  |
| **distribution** | [**AiModelCitationTotalsAllOfDistribution**](AiModelCitationTotalsAllOfDistribution.md) |  |  |
| **model** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AiModelCitationsPerAnswerResponseByModelInner.new(
  answers: null,
  average_citations: null,
  no_citations_rate: null,
  more_than_5_rate: null,
  more_than_10_rate: null,
  citations: null,
  visible_citations: null,
  average_visible_citations: null,
  no_citations: null,
  more_than_5: null,
  more_than_10: null,
  distribution: null,
  model: null
)
```


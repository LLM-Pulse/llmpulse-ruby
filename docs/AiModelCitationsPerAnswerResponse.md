# LLMPulse::AiModelCitationsPerAnswerResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **from** | **Time** | Start of the tracking period holding the first day asked for |  |
| **to** | **Time** |  |  |
| **cadence** | **String** | The account&#39;s current tracking cadence: daily, weekly or monthly. Chart periods before a switch from weekly to daily stay weekly. |  |
| **filters** | [**AiModelCitationsPerAnswerResponseFilters**](AiModelCitationsPerAnswerResponseFilters.md) |  |  |
| **summary** | [**AiModelCitationTotals**](AiModelCitationTotals.md) |  |  |
| **by_model** | [**Array&lt;AiModelCitationsPerAnswerResponseByModelInner&gt;**](AiModelCitationsPerAnswerResponseByModelInner.md) | One row per model read, in the order of the AI Model Insights page. A model without answers in the window keeps its row, with counts at 0 and averages and rates null. |  |
| **chart** | [**Array&lt;AiModelCitationsPerAnswerResponseChartInner&gt;**](AiModelCitationsPerAnswerResponseChartInner.md) | One row per tracking period and model holding an answer, oldest first. A period in which a model did not answer has no row for it; a rate of 0 is a real 0. |  |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AiModelCitationsPerAnswerResponse.new(
  project_id: null,
  from: null,
  to: null,
  cadence: null,
  filters: null,
  summary: null,
  by_model: null,
  chart: null,
  request_id: null
)
```


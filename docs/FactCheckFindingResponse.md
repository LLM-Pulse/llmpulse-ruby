# LLMPulse::FactCheckFindingResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **title** | **String** | What the AI answers say |  |
| **truth** | **String** | What is true, from the brand&#39;s facts | [optional] |
| **topic** | **String** |  |  |
| **severity** | **String** |  |  |
| **status** | **String** |  |  |
| **fixed_at** | **Time** | When someone marked the source of the error fixed | [optional] |
| **project_id** | **Integer** |  |  |
| **fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] |
| **from** | **Date** |  | [optional] |
| **to** | **Date** |  | [optional] |
| **explanation** | **String** | Why the claim is wrong | [optional] |
| **evidence_quote** | **String** | What the brand&#39;s site says | [optional] |
| **evidence_url** | **String** |  | [optional] |
| **outdated** | **Boolean** | The claim was true once; the site has since changed | [optional] |
| **first_seen_at** | **Time** |  | [optional] |
| **last_seen_at** | **Time** |  | [optional] |
| **own_site** | **Boolean** | A page of the brand&#39;s own site states it | [optional] |
| **fact** | [**FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  | [optional] |
| **answers** | **Integer** | Answers in the window that repeat it |  |
| **share** | **Float** | Percentage of the answers checked in the window that repeat it, 0 to 100 |  |
| **models** | [**Array&lt;FactCheckFindingResponseAllOfModels&gt;**](FactCheckFindingResponseAllOfModels.md) | Answers that repeat it per AI model, all time |  |
| **examples** | [**Array&lt;FactCheckFindingResponseAllOfExamples&gt;**](FactCheckFindingResponseAllOfExamples.md) | The latest answers that repeat it, all time (at most 5) |  |
| **pages_checked** | **Boolean** | False while the cited pages are still being read | [optional] |
| **pages** | [**Array&lt;FactCheckFindingResponseAllOfPages&gt;**](FactCheckFindingResponseAllOfPages.md) | Cited pages that state the error |  |
| **granularity** | **String** | The tracking period of series: day, week or month; null for a not_error finding | [optional] |
| **series** | [**Array&lt;FactCheckSeriesPoint&gt;**](FactCheckSeriesPoint.md) | Share of the answers checked that repeat it, per tracking period |  |
| **fix_impact** | [**FactCheckFindingResponseAllOfFixImpact**](FactCheckFindingResponseAllOfFixImpact.md) |  | [optional] |
| **app_url** | **String** |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckFindingResponse.new(
  id: null,
  title: null,
  truth: null,
  topic: null,
  severity: null,
  status: null,
  fixed_at: null,
  project_id: null,
  fact_sheet: null,
  from: null,
  to: null,
  explanation: null,
  evidence_quote: null,
  evidence_url: null,
  outdated: null,
  first_seen_at: null,
  last_seen_at: null,
  own_site: null,
  fact: null,
  answers: null,
  share: null,
  models: null,
  examples: null,
  pages_checked: null,
  pages: null,
  granularity: null,
  series: null,
  fix_impact: null,
  app_url: null,
  request_id: null
)
```


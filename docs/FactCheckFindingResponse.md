# LLMPulse::FactCheckFindingResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **title** | **String** |  |  |
| **truth** | **String** |  | [optional] |
| **topic** | **String** |  |  |
| **severity** | **String** |  |  |
| **status** | **String** |  |  |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  | [optional] |
| **fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] |
| **diff_status** | **String** |  | [optional] |
| **explanation** | **String** |  | [optional] |
| **evidence_quote** | **String** |  | [optional] |
| **evidence_url** | **String** |  | [optional] |
| **outdated** | **Boolean** |  | [optional] |
| **first_seen_at** | **Time** |  | [optional] |
| **last_seen_at** | **Time** |  | [optional] |
| **own_site** | **Boolean** |  | [optional] |
| **fact** | [**FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  | [optional] |
| **answers** | **Integer** |  |  |
| **share** | **Float** |  |  |
| **models** | [**Array&lt;FactCheckFindingResponseAllOfModels&gt;**](FactCheckFindingResponseAllOfModels.md) |  |  |
| **examples** | [**Array&lt;FactCheckFindingResponseAllOfExamples&gt;**](FactCheckFindingResponseAllOfExamples.md) |  |  |
| **pages_checked** | **Boolean** |  | [optional] |
| **pages** | [**Array&lt;FactCheckFindingResponseAllOfPages&gt;**](FactCheckFindingResponseAllOfPages.md) |  |  |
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
  project_id: null,
  run_id: null,
  fact_sheet: null,
  diff_status: null,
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
  app_url: null,
  request_id: null
)
```


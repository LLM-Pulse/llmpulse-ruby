# LLMPulse::FactCheckSummaryResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **enabled** | **Boolean** |  |  |
| **fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] |
| **run** | [**FactCheckRun**](FactCheckRun.md) |  | [optional] |
| **in_flight_run** | [**FactCheckRun**](FactCheckRun.md) |  | [optional] |
| **quota** | [**FactCheckQuota**](FactCheckQuota.md) |  | [optional] |
| **model** | **String** |  | [optional] |
| **facts_status** | **String** |  | [optional] |
| **facts_refreshed_at** | **Time** |  | [optional] |
| **answers_checked** | **Integer** |  |  |
| **answers_with_error** | **Integer** |  | [optional] |
| **accuracy** | **Float** |  |  |
| **findings** | [**FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  |  |
| **pages_stating_errors** | **Integer** |  | [optional] |
| **diff** | [**FactCheckDiffSummary**](FactCheckDiffSummary.md) |  | [optional] |
| **app_url** | **String** |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckSummaryResponse.new(
  project_id: null,
  enabled: null,
  fact_sheet: null,
  run: null,
  in_flight_run: null,
  quota: null,
  model: null,
  facts_status: null,
  facts_refreshed_at: null,
  answers_checked: null,
  answers_with_error: null,
  accuracy: null,
  findings: null,
  pages_stating_errors: null,
  diff: null,
  app_url: null,
  request_id: null
)
```


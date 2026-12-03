# LLMPulse::FactCheckSummaryResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **enabled** | **Boolean** | Fact Check is on for the project. When false every count is zero. |  |
| **fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] |
| **from** | **Date** |  |  |
| **to** | **Date** |  |  |
| **model** | **String** | The AI model the counts are narrowed to, or null for all | [optional] |
| **facts_status** | **String** | The read of the brand&#39;s site: idle before the first read, building while it runs, ready once read, failed when the last read failed; null while Fact Check is off and for a fact sheet | [optional] |
| **facts_refreshed_at** | **Time** |  | [optional] |
| **first_results_at** | **Time** | When the first check against the website finished. Null until then, and for a fact sheet. | [optional] |
| **first_check** | [**FactCheckSummaryResponseFirstCheck**](FactCheckSummaryResponseFirstCheck.md) |  | [optional] |
| **answers_checked** | **Integer** | Answers checked in the window |  |
| **answers_with_error** | **Integer** | Checked answers holding at least one confirmed error | [optional] |
| **accuracy** | **Float** | Percentage of checked answers with no confirmed error, 0 to 100. Null until an answer was checked. |  |
| **answers_waiting** | **Integer** | Answers queued for a check, project-wide | [optional] |
| **findings_verifying** | **Integer** | Findings waiting for the second pass against the live site, project-wide | [optional] |
| **findings** | [**FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  |  |
| **pages_stating_errors** | **Integer** | Cited pages that state a confirmed error seen in the window | [optional] |
| **granularity** | **String** | The tracking period of accuracy_series: day, week or month, from the account tracking cadence; null while Fact Check is off | [optional] |
| **accuracy_series** | [**Array&lt;FactCheckSeriesPoint&gt;**](FactCheckSeriesPoint.md) | Accuracy per tracking period, only for periods with checked answers |  |
| **app_url** | **String** | The Fact Check page in the app | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckSummaryResponse.new(
  project_id: null,
  enabled: null,
  fact_sheet: null,
  from: null,
  to: null,
  model: null,
  facts_status: null,
  facts_refreshed_at: null,
  first_results_at: null,
  first_check: null,
  answers_checked: null,
  answers_with_error: null,
  accuracy: null,
  answers_waiting: null,
  findings_verifying: null,
  findings: null,
  pages_stating_errors: null,
  granularity: null,
  accuracy_series: null,
  app_url: null,
  request_id: null
)
```


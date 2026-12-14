# LLMPulse::TechnicalGeoReportResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **report_type** | **String** | The report_type requested (agent_readiness for ai_readiness) |  |
| **project_id** | **Integer** |  |  |
| **batch_id** | **Integer** | Bundle the report was created in; null for a report created on its own |  |
| **url** | **String** | The page analysed; null for the domain-level types (robots_txt, agent_readiness, llms_txt, ai_visibility) |  |
| **domain** | **String** |  |  |
| **country_code** | **String** | Set only on llms_txt and ai_visibility reports |  |
| **output_language_code** | **String** | ISO 639-1 code an llms_txt report was requested in; null for an llms_txt report written in the website&#39;s own language and for every other type |  |
| **status** | **String** | Depends on report_type. Every type ends completed or failed; ai_visibility can also end insufficient_data |  |
| **result_available** | **Boolean** | Whether status is completed |  |
| **overall_score** | **Float** | Null until the report completes, and always for llms_txt. For a robots_txt report whose file was found, the share of AI crawlers that can reach the site (0-100, two decimals): a crawler kept out of only some paths counts as reaching it, one closed site-wide (or all but a few paths) as blocked, the same score a robots.txt GEO audit run reports. A missing file scores 100, an unreadable one 0 |  |
| **created_at** | **Time** |  |  |
| **updated_at** | **Time** |  |  |
| **result_data** | **Hash&lt;String, Object&gt;** | The full result once the report has completed; null before that. Its shape depends on report_type; an llms_txt report returns its files as LlmsTxtTechnicalGeoReport describes |  |
| **error_message** | **String** | Why the report failed, or why an ai_visibility report found insufficient data; null otherwise |  |
| **poll_after_seconds** | **Integer** | Seconds to wait before polling again while the report runs; null once it has finished |  |
| **app_url** | **String** | Opens this report in the app | [optional] |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::TechnicalGeoReportResponse.new(
  id: null,
  report_type: null,
  project_id: null,
  batch_id: null,
  url: null,
  domain: null,
  country_code: null,
  output_language_code: null,
  status: null,
  result_available: null,
  overall_score: null,
  created_at: null,
  updated_at: null,
  result_data: null,
  error_message: null,
  poll_after_seconds: null,
  app_url: null,
  request_id: null
)
```


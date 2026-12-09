# LLMPulse::SearchConsoleAiComparisonResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **property** | [**SearchConsoleProperty**](SearchConsoleProperty.md) |  | [optional] |
| **properties** | [**Array&lt;SearchConsoleProperty&gt;**](SearchConsoleProperty.md) |  | [optional] |
| **excluded_properties** | [**Array&lt;SearchConsoleExcludedProperty&gt;**](SearchConsoleExcludedProperty.md) |  | [optional] |
| **property_errors** | [**Array&lt;SearchConsolePropertyError&gt;**](SearchConsolePropertyError.md) |  | [optional] |
| **from** | **Date** |  | [optional] |
| **to** | **Date** |  | [optional] |
| **data_through** | **Date** |  | [optional] |
| **search_type** | **String** |  | [optional] |
| **generative_ai_available_since** | **Date** |  | [optional] |
| **window_predates_generative_ai** | **Boolean** |  | [optional] |
| **totals** | [**SearchConsoleAiComparisonResponseTotals**](SearchConsoleAiComparisonResponseTotals.md) |  | [optional] |
| **previous** | [**SearchConsoleAiComparisonResponsePrevious**](SearchConsoleAiComparisonResponsePrevious.md) |  | [optional] |
| **by_device** | [**Array&lt;SearchConsoleAiComparisonSlice&gt;**](SearchConsoleAiComparisonSlice.md) |  | [optional] |
| **by_country** | [**Array&lt;SearchConsoleAiComparisonSlice&gt;**](SearchConsoleAiComparisonSlice.md) |  | [optional] |
| **sections** | [**Array&lt;SearchConsoleAiComparisonSection&gt;**](SearchConsoleAiComparisonSection.md) |  | [optional] |
| **page_coverage** | [**SearchConsoleAiComparisonResponsePageCoverage**](SearchConsoleAiComparisonResponsePageCoverage.md) |  | [optional] |
| **view** | **String** |  | [optional] |
| **sort** | **String** |  | [optional] |
| **direction** | **String** |  | [optional] |
| **page** | **Integer** |  | [optional] |
| **per_page** | **Integer** |  | [optional] |
| **total** | **Integer** |  | [optional] |
| **truncated** | **Boolean** |  | [optional] |
| **data** | [**Array&lt;SearchConsoleAiComparisonPageRow&gt;**](SearchConsoleAiComparisonPageRow.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::SearchConsoleAiComparisonResponse.new(
  project_id: null,
  property: null,
  properties: null,
  excluded_properties: null,
  property_errors: null,
  from: null,
  to: null,
  data_through: null,
  search_type: null,
  generative_ai_available_since: null,
  window_predates_generative_ai: null,
  totals: null,
  previous: null,
  by_device: null,
  by_country: null,
  sections: null,
  page_coverage: null,
  view: null,
  sort: null,
  direction: null,
  page: null,
  per_page: null,
  total: null,
  truncated: null,
  data: null,
  request_id: null
)
```


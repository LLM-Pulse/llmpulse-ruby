# LLMPulse::SearchConsoleBingComparisonResponse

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
| **data_through** | **Date** | The last day Google has data for | [optional] |
| **site** | **String** | The Bing Webmaster Tools site compared (e.g. https://example.com/) | [optional] |
| **sync_status** | **String** | State of the Bing site&#39;s daily sync: pending, syncing, completed, failed or on_hold | [optional] |
| **history_current** | **Boolean** | False right after the Bing site was changed and before its first sync; Bing then has no rows. | [optional] |
| **dimension** | **String** |  | [optional] |
| **compared_from** | **Date** | First day compared on both engines, the Saturday opening the first Bing week in the window (from when the window holds no Bing week) | [optional] |
| **compared_to** | **Date** | Last day compared on both engines, the Friday closing the last Bing week in the window (to when the window holds no Bing week) | [optional] |
| **bing_weeks** | **Integer** | Bing weeks whose week_ending falls in the window | [optional] |
| **counts** | [**SearchConsoleBingComparisonResponseCounts**](SearchConsoleBingComparisonResponseCounts.md) |  | [optional] |
| **leads** | [**SearchConsoleBingComparisonResponseLeads**](SearchConsoleBingComparisonResponseLeads.md) |  | [optional] |
| **shared_bing_share** | **Float** | Bing&#39;s part (0..1) of the clicks on rows both engines list. Null without clicks on them. | [optional] |
| **presence** | **String** |  | [optional] |
| **sort** | **String** |  | [optional] |
| **direction** | **String** |  | [optional] |
| **page** | **Integer** |  | [optional] |
| **per_page** | **Integer** |  | [optional] |
| **total** | **Integer** | Rows that match presence and search | [optional] |
| **truncated** | **Boolean** | True when Google or Bing listed more than the 1,000 rows by clicks compared | [optional] |
| **data** | [**Array&lt;SearchConsoleBingComparisonResponseDataInner&gt;**](SearchConsoleBingComparisonResponseDataInner.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::SearchConsoleBingComparisonResponse.new(
  project_id: null,
  property: null,
  properties: null,
  excluded_properties: null,
  property_errors: null,
  from: null,
  to: null,
  data_through: null,
  site: null,
  sync_status: null,
  history_current: null,
  dimension: null,
  compared_from: null,
  compared_to: null,
  bing_weeks: null,
  counts: null,
  leads: null,
  shared_bing_share: null,
  presence: null,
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


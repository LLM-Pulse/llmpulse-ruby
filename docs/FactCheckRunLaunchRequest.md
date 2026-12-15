# LLMPulse::FactCheckRunLaunchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | The project id to check |  |
| **mode** | **String** | website (default) checks against the brand&#39;s website facts; fact_sheet checks against a custom fact sheet (requires fact_sheet_id) | [optional][default to &#39;website&#39;] |
| **fact_sheet_id** | **Integer** | Required when mode is fact_sheet. Id from GET /fact_check/sheets | [optional] |
| **refresh_facts** | **Boolean** | When mode is website, force re-reading facts from the brand&#39;s website even if facts were read within the last 14 days | [optional][default to false] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckRunLaunchRequest.new(
  project_id: null,
  mode: null,
  fact_sheet_id: null,
  refresh_facts: null
)
```


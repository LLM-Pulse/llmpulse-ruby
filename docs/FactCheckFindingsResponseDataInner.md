# LLMPulse::FactCheckFindingsResponseDataInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **title** | **String** |  |  |
| **truth** | **String** |  | [optional] |
| **topic** | **String** |  |  |
| **severity** | **String** |  |  |
| **status** | **String** |  |  |
| **run_id** | **Integer** |  | [optional] |
| **diff_status** | **String** | Change vs the previous completed run of the same mode and fact sheet; null for the first run or non-confirmed findings | [optional] |
| **answers** | **Integer** | Answers in the run that repeat it |  |
| **share** | **Float** | Percentage of the answers checked in the run that repeat it, 0 to 100 |  |
| **last_seen_at** | **Time** | The latest answer in the run that repeats it | [optional] |
| **own_site** | **Boolean** | A page of the brand&#39;s own site states it, so the fix is on that site | [optional] |
| **fact_id** | **Integer** | The fact it contradicts (GET /fact_check/facts) | [optional] |
| **app_url** | **String** | The finding&#39;s page in the app | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckFindingsResponseDataInner.new(
  id: null,
  title: null,
  truth: null,
  topic: null,
  severity: null,
  status: null,
  run_id: null,
  diff_status: null,
  answers: null,
  share: null,
  last_seen_at: null,
  own_site: null,
  fact_id: null,
  app_url: null
)
```


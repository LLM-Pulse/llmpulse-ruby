# LLMPulse::FactCheckFindingsResponseDataInner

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
| **answers** | **Integer** | Answers in the window that repeat it |  |
| **share** | **Float** | Percentage of the answers checked in the window that repeat it, 0 to 100 |  |
| **last_seen_at** | **Time** | The latest answer in the window that repeats it | [optional] |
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
  fixed_at: null,
  answers: null,
  share: null,
  last_seen_at: null,
  own_site: null,
  fact_id: null,
  app_url: null
)
```


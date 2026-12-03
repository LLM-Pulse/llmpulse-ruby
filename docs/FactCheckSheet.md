# LLMPulse::FactCheckSheet

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** | Pass it as fact_sheet_id to the other Fact Check endpoints |  |
| **name** | **String** |  |  |
| **period** | **String** | The period its facts cover, such as 9M 2026; null when its facts are simply true now | [optional] |
| **status** | **String** | draft: checks nothing yet; active: checks answers; archived: replaced, ended or stopped, keeps its results |  |
| **checks_from** | **Date** | It checks answers from this day |  |
| **checks_until** | **Date** | The last day it checks answers, or null to check until another fact sheet replaces it | [optional] |
| **collection** | [**FactCheckSheetCollection**](FactCheckSheetCollection.md) |  | [optional] |
| **facts** | **Integer** | Accepted facts it checks answers against |  |
| **answers_checked** | **Integer** | Answers it checked to date |  |
| **errors** | **Integer** | Its confirmed errors |  |
| **created_at** | **Time** |  | [optional] |
| **app_url** | **String** | The fact sheet&#39;s results in the app | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckSheet.new(
  id: null,
  name: null,
  period: null,
  status: null,
  checks_from: null,
  checks_until: null,
  collection: null,
  facts: null,
  answers_checked: null,
  errors: null,
  created_at: null,
  app_url: null
)
```


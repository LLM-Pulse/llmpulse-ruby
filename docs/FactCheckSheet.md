# LLMPulse::FactCheckSheet

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **name** | **String** |  |  |
| **period** | **String** |  | [optional] |
| **status** | **String** |  |  |
| **checks_from** | **Date** |  |  |
| **checks_until** | **Date** |  | [optional] |
| **collection** | [**FactCheckSheetCollection**](FactCheckSheetCollection.md) |  | [optional] |
| **facts** | **Integer** |  |  |
| **runs** | **Integer** | Completed Fact Check runs using this sheet |  |
| **answers_checked** | **Integer** | Answers checked in its latest completed run |  |
| **errors** | **Integer** | Confirmed errors in its latest completed run |  |
| **created_at** | **Time** |  | [optional] |
| **app_url** | **String** | The fact sheet&#39;s page in the app | [optional] |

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
  runs: null,
  answers_checked: null,
  errors: null,
  created_at: null,
  app_url: null
)
```


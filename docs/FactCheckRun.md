# LLMPulse::FactCheckRun

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **mode** | **String** |  |  |
| **status** | **String** |  |  |
| **stage** | **String** |  |  |
| **fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] |
| **window_from** | **Date** |  |  |
| **window_to** | **Date** |  |  |
| **sample_size** | **Integer** |  |  |
| **answers_total** | **Integer** |  |  |
| **answers_checked** | **Integer** |  |  |
| **answers_with_error** | **Integer** |  |  |
| **accuracy** | **Float** |  | [optional] |
| **confirmed_count** | **Integer** |  |  |
| **partly_true_count** | **Integer** |  |  |
| **not_error_count** | **Integer** |  |  |
| **started_at** | **Time** |  | [optional] |
| **completed_at** | **Time** |  | [optional] |
| **created_at** | **Time** |  |  |
| **error_message** | **String** |  | [optional] |
| **app_url** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckRun.new(
  id: null,
  mode: null,
  status: null,
  stage: null,
  fact_sheet: null,
  window_from: null,
  window_to: null,
  sample_size: null,
  answers_total: null,
  answers_checked: null,
  answers_with_error: null,
  accuracy: null,
  confirmed_count: null,
  partly_true_count: null,
  not_error_count: null,
  started_at: null,
  completed_at: null,
  created_at: null,
  error_message: null,
  app_url: null
)
```


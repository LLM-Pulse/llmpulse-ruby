# LLMPulse::GetOnDemandBatch200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **status** | **String** |  |  |
| **project_id** | **Integer** |  |  |
| **models** | **Array&lt;String&gt;** |  |  |
| **runs** | **Integer** |  |  |
| **country_code** | **String** |  |  |
| **language_code** | **String** |  |  |
| **items_count** | **Integer** |  |  |
| **completed_count** | **Integer** |  |  |
| **failed_count** | **Integer** |  |  |
| **pending_count** | **Integer** |  |  |
| **progress_percent** | **Integer** |  |  |
| **credits_reserved** | **Integer** |  |  |
| **credits_charged** | **Integer** |  |  |
| **credits_refunded** | **Integer** |  |  |
| **credit_month** | **Date** |  |  |
| **metadata** | **Hash&lt;String, Object&gt;** |  |  |
| **webhook_url** | **String** |  |  |
| **expires_at** | **Time** |  |  |
| **completed_at** | **Time** |  |  |
| **created_at** | **Time** |  |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::GetOnDemandBatch200Response.new(
  id: null,
  status: null,
  project_id: null,
  models: null,
  runs: null,
  country_code: null,
  language_code: null,
  items_count: null,
  completed_count: null,
  failed_count: null,
  pending_count: null,
  progress_percent: null,
  credits_reserved: null,
  credits_charged: null,
  credits_refunded: null,
  credit_month: null,
  metadata: null,
  webhook_url: null,
  expires_at: null,
  completed_at: null,
  created_at: null,
  request_id: null
)
```


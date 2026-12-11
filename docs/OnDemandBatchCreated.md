# LLMPulse::OnDemandBatchCreated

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
| **replayed** | **Boolean** |  |  |
| **webhook_secret** | **String** | Secret that signs the &#x60;webhook_url&#x60; callback of this batch (&#x60;X-LLMPulse-Signature&#x60; is &#x60;sha256&#x3D;&#x60; plus the hex HMAC-SHA256 of the raw request body with this secret). Returned only by this call; &#x60;null&#x60; without &#x60;webhook_url&#x60;. |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::OnDemandBatchCreated.new(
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
  replayed: null,
  webhook_secret: null,
  request_id: null
)
```


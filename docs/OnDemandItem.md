# LLMPulse::OnDemandItem

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **batch_id** | **Integer** |  |  |
| **prompt_index** | **Integer** |  |  |
| **run_index** | **Integer** |  |  |
| **prompt** | **String** |  |  |
| **model** | **String** |  |  |
| **country_code** | **String** |  |  |
| **language_code** | **String** |  |  |
| **status** | **String** |  |  |
| **credits_cost** | **Integer** |  |  |
| **credit_state** | **String** |  |  |
| **raw_response** | **String** |  |  |
| **citations** | **Array&lt;Hash&lt;String, Object&gt;&gt;** |  |  |
| **fan_out_queries** | **Array&lt;String&gt;** |  |  |
| **shopping_products** | **Array&lt;Hash&lt;String, Object&gt;&gt;** |  |  |
| **local_businesses** | **Array&lt;Hash&lt;String, Object&gt;&gt;** |  |  |
| **ads** | **Array&lt;Hash&lt;String, Object&gt;&gt;** |  |  |
| **mentions** | **Hash&lt;String, Object&gt;** |  |  |
| **error_code** | **String** |  |  |
| **duration** | **Float** |  |  |
| **executed_at** | **Time** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::OnDemandItem.new(
  id: null,
  batch_id: null,
  prompt_index: null,
  run_index: null,
  prompt: null,
  model: null,
  country_code: null,
  language_code: null,
  status: null,
  credits_cost: null,
  credit_state: null,
  raw_response: null,
  citations: null,
  fan_out_queries: null,
  shopping_products: null,
  local_businesses: null,
  ads: null,
  mentions: null,
  error_code: null,
  duration: null,
  executed_at: null
)
```


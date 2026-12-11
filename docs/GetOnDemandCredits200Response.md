# LLMPulse::GetOnDemandCredits200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **enabled** | **Boolean** |  |  |
| **unlimited** | **Boolean** |  |  |
| **soft_cap_enabled** | **Boolean** |  |  |
| **month** | **Date** |  |  |
| **resets_at** | **Time** |  |  |
| **allowance** | **Integer** |  |  |
| **used** | **Integer** |  |  |
| **reserved** | **Integer** |  |  |
| **remaining** | **Integer** |  |  |
| **overage** | **Integer** | Credits reserved past the allowance under a soft cap in this calendar month. |  |
| **monthly_allowance** | **Integer** | Credits agreed with sales for this calendar month, renewed at resets_at. Null when unlimited. |  |
| **pack_allowance** | **Integer** | Credit-pack credits for the current pack period, prorated when the pack was bought partway through it. 0 outside a paid pack period. |  |
| **pack_used** | **Integer** |  |  |
| **pack_reserved** | **Integer** |  |  |
| **pack_period_start** | **Time** |  |  |
| **pack_period_end** | **Time** | When the pack credits of this period end. The next period&#39;s credits are granted once its renewal is paid. |  |
| **models** | [**Array&lt;GetOnDemandCredits200ResponseModelsInner&gt;**](GetOnDemandCredits200ResponseModelsInner.md) |  |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::GetOnDemandCredits200Response.new(
  enabled: null,
  unlimited: null,
  soft_cap_enabled: null,
  month: null,
  resets_at: null,
  allowance: null,
  used: null,
  reserved: null,
  remaining: null,
  overage: null,
  monthly_allowance: null,
  pack_allowance: null,
  pack_used: null,
  pack_reserved: null,
  pack_period_start: null,
  pack_period_end: null,
  models: null,
  request_id: null
)
```


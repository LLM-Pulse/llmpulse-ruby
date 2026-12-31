# LLMPulse::CreateOnDemandBatchRequestLocation

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **city** | **String** |  | [optional] |
| **district** | **String** |  | [optional] |
| **region** | **String** |  | [optional] |
| **country_code** | **String** | Country of the place. It does not replace the top-level &#x60;country_code&#x60;, which defaults to US. | [optional] |
| **latitude** | **Float** |  | [optional] |
| **longitude** | **Float** |  | [optional] |
| **radius_m** | **Integer** |  | [optional] |
| **kind** | **String** | One of &#x60;city&#x60; (default), &#x60;neighborhood&#x60; or &#x60;point&#x60;. | [optional] |
| **timezone** | **String** | IANA time zone, e.g. &#x60;Europe/Madrid&#x60;. | [optional] |
| **label** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::CreateOnDemandBatchRequestLocation.new(
  city: null,
  district: null,
  region: null,
  country_code: null,
  latitude: null,
  longitude: null,
  radius_m: null,
  kind: null,
  timezone: null,
  label: null
)
```


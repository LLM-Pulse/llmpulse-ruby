# LLMPulse::TrackingLocationListItem

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **label** | **String** | Display label unique within the project |  |
| **kind** | **String** | Location precision: city (~10 km), neighborhood (~1.5 km) or point (~300 m) |  |
| **latitude** | **Float** | Latitude in decimal degrees (-90 to 90), rounded to 6 decimal places |  |
| **longitude** | **Float** | Longitude in decimal degrees (-180 to 180), rounded to 6 decimal places |  |
| **radius_m** | **Integer** | Radius in meters implied by kind (10000 for city, 1500 for neighborhood, 300 for point) |  |
| **country_code** | **String** | ISO 3166-1 alpha-2 country code |  |
| **region** | **String** | State, province or region name |  |
| **city** | **String** | City name |  |
| **district** | **String** | District or neighborhood name |  |
| **postal_code** | **String** | Postal code |  |
| **timezone** | **String** | IANA timezone identifier (e.g. Europe/Madrid) |  |
| **prompts_count** | **Integer** | Active prompts attached to this location |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::TrackingLocationListItem.new(
  id: null,
  label: null,
  kind: null,
  latitude: null,
  longitude: null,
  radius_m: null,
  country_code: null,
  region: null,
  city: null,
  district: null,
  postal_code: null,
  timezone: null,
  prompts_count: null
)
```


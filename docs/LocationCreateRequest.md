# LLMPulse::LocationCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **query** | **String** | City name to resolve when an unambiguous match exists (alternative to latitude and longitude) | [optional] |
| **label** | **String** | Display label unique within the project (required when creating from coordinates; optional override when creating from query) | [optional] |
| **kind** | **String** | Location precision. Only city (~10 km) can be created; defaults to city | [optional] |
| **latitude** | **Float** | Latitude in decimal degrees (-90 to 90). Required when query is omitted | [optional] |
| **longitude** | **Float** | Longitude in decimal degrees (-180 to 180). Required when query is omitted | [optional] |
| **country_code** | **String** | ISO 3166-1 alpha-2 country code (defaults to the project country when creating from coordinates; narrows matches when creating from query) | [optional] |
| **region** | **String** | Optional state, province or region name | [optional] |
| **city** | **String** | Optional city name | [optional] |
| **district** | **String** | Optional district or neighborhood name (not stored for a city) | [optional] |
| **postal_code** | **String** | Optional postal code (not stored for a city) | [optional] |
| **timezone** | **String** | Optional IANA timezone identifier (e.g. America/New_York) | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::LocationCreateRequest.new(
  project_id: null,
  query: null,
  label: null,
  kind: null,
  latitude: null,
  longitude: null,
  country_code: null,
  region: null,
  city: null,
  district: null,
  postal_code: null,
  timezone: null
)
```


# LLMPulse::LocationsListResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **locations** | [**Array&lt;TrackingLocationListItem&gt;**](TrackingLocationListItem.md) |  |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::LocationsListResponse.new(
  project_id: null,
  locations: null,
  request_id: null
)
```


# LLMPulse::LocationLookupResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **query** | **String** |  |  |
| **candidates** | [**Array&lt;TrackingLocationCandidate&gt;**](TrackingLocationCandidate.md) |  |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::LocationLookupResponse.new(
  project_id: null,
  query: null,
  candidates: null,
  request_id: null
)
```


# LLMPulse::UrlSegmentationsListResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **limits** | [**UrlSegmentationLimits**](UrlSegmentationLimits.md) |  | [optional] |
| **total** | **Integer** |  | [optional] |
| **data** | [**Array&lt;UrlSegmentationDimension&gt;**](UrlSegmentationDimension.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationsListResponse.new(
  project_id: null,
  limits: null,
  total: null,
  data: null,
  request_id: null
)
```


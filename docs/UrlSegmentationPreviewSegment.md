# LLMPulse::UrlSegmentationPreviewSegment

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **index** | **Integer** |  | [optional] |
| **slug** | **String** |  | [optional] |
| **name** | **String** |  | [optional] |
| **color** | **String** |  | [optional] |
| **is_other** | **Boolean** |  | [optional] |
| **url_count** | **Integer** |  | [optional] |
| **requests** | **Integer** |  | [optional] |
| **url_share_pct** | **Float** |  | [optional] |
| **request_share_pct** | **Float** |  | [optional] |
| **sample_urls** | [**Array&lt;UrlSegmentationSampleUrl&gt;**](UrlSegmentationSampleUrl.md) |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationPreviewSegment.new(
  index: null,
  slug: null,
  name: null,
  color: null,
  is_other: null,
  url_count: null,
  requests: null,
  url_share_pct: null,
  request_share_pct: null,
  sample_urls: null
)
```


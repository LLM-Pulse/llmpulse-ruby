# LLMPulse::UrlSegmentationSuggestedAddition

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **action** | **String** |  | [optional] |
| **reason** | **String** |  | [optional] |
| **target_slug** | **String** |  | [optional] |
| **target_name** | **String** |  | [optional] |
| **rule** | [**UrlSegmentationRule**](UrlSegmentationRule.md) |  | [optional] |
| **add_clauses** | **Array&lt;Array&lt;UrlSegmentationCondition&gt;&gt;** |  | [optional] |
| **dsl_snippet** | **String** |  | [optional] |
| **added_urls** | **Integer** |  | [optional] |
| **added_requests** | **Integer** |  | [optional] |
| **added_url_share_pct** | **Float** |  | [optional] |
| **added_request_share_pct** | **Float** |  | [optional] |
| **sample_matched_urls** | [**Array&lt;UrlSegmentationSampleUrl&gt;**](UrlSegmentationSampleUrl.md) |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationSuggestedAddition.new(
  action: null,
  reason: null,
  target_slug: null,
  target_name: null,
  rule: null,
  add_clauses: null,
  dsl_snippet: null,
  added_urls: null,
  added_requests: null,
  added_url_share_pct: null,
  added_request_share_pct: null,
  sample_matched_urls: null
)
```


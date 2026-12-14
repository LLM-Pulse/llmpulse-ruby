# LLMPulse::UrlSegmentationPreviewResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  | [optional] |
| **valid** | **Boolean** |  | [optional] |
| **total_urls** | **Integer** |  | [optional] |
| **total_requests** | **Integer** |  | [optional] |
| **matched_urls** | **Integer** |  | [optional] |
| **matched_requests** | **Integer** |  | [optional] |
| **coverage_urls_pct** | **Float** |  | [optional] |
| **coverage_requests_pct** | **Float** |  | [optional] |
| **sample_source** | **String** |  | [optional] |
| **truncated** | **Boolean** |  | [optional] |
| **query_stripped_warning** | **Boolean** |  | [optional] |
| **duration_ms** | **Float** |  | [optional] |
| **dsl_source** | **String** |  | [optional] |
| **segments** | [**Array&lt;UrlSegmentationPreviewSegment&gt;**](UrlSegmentationPreviewSegment.md) |  | [optional] |
| **unmatched_urls** | [**Array&lt;UrlSegmentationSampleUrl&gt;**](UrlSegmentationSampleUrl.md) |  | [optional] |
| **suggested_additions** | [**Array&lt;UrlSegmentationSuggestedAddition&gt;**](UrlSegmentationSuggestedAddition.md) | Present when suggest_unmatched&#x3D;true; validated additive AI rule suggestions covering unmatched URLs. | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::UrlSegmentationPreviewResponse.new(
  project_id: null,
  valid: null,
  total_urls: null,
  total_requests: null,
  matched_urls: null,
  matched_requests: null,
  coverage_urls_pct: null,
  coverage_requests_pct: null,
  sample_source: null,
  truncated: null,
  query_stripped_warning: null,
  duration_ms: null,
  dsl_source: null,
  segments: null,
  unmatched_urls: null,
  suggested_additions: null,
  request_id: null
)
```


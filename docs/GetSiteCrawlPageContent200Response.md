# LLMPulse::GetSiteCrawlPageContent200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  |  |
| **found** | **Boolean** |  | [optional] |
| **path** | **String** |  | [optional] |
| **url_hash** | **String** |  | [optional] |
| **format** | **String** |  | [optional] |
| **source** | **String** |  | [optional] |
| **has_rendered_html** | **Boolean** |  | [optional] |
| **raw_html_bytes** | **Integer** |  | [optional] |
| **rendered_html_bytes** | **Integer** |  | [optional] |
| **compare_run_id** | **Integer** |  | [optional] |
| **content** | **String** |  | [optional] |
| **diff** | **Object** |  | [optional] |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::GetSiteCrawlPageContent200Response.new(
  project_id: null,
  run_id: null,
  found: null,
  path: null,
  url_hash: null,
  format: null,
  source: null,
  has_rendered_html: null,
  raw_html_bytes: null,
  rendered_html_bytes: null,
  compare_run_id: null,
  content: null,
  diff: null,
  request_id: null
)
```


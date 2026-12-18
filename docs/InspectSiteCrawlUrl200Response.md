# LLMPulse::InspectSiteCrawlUrl200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  |  |
| **found** | **Boolean** |  | [optional] |
| **page** | **Object** |  | [optional] |
| **inlinks** | **Array&lt;Object&gt;** |  | [optional] |
| **custom_extracts** | **Object** |  | [optional] |
| **hreflangs** | **Array&lt;Object&gt;** |  | [optional] |
| **logs_by_bot** | **Array&lt;Object&gt;** |  | [optional] |
| **ai_citations** | **Object** |  | [optional] |
| **has_html_archive** | **Boolean** |  | [optional] |
| **has_rendered_html** | **Boolean** |  | [optional] |
| **js_parity** | **Object** |  | [optional] |
| **crux** | **Object** |  | [optional] |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::InspectSiteCrawlUrl200Response.new(
  project_id: null,
  run_id: null,
  found: null,
  page: null,
  inlinks: null,
  custom_extracts: null,
  hreflangs: null,
  logs_by_bot: null,
  ai_citations: null,
  has_html_archive: null,
  has_rendered_html: null,
  js_parity: null,
  crux: null,
  request_id: null
)
```


# LLMPulse::StartSiteCrawl200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **dry_run** | **Boolean** |  |  |
| **mode** | **String** |  | [optional] |
| **render_mode** | **String** |  | [optional] |
| **max_rendered_urls** | **Integer** |  | [optional] |
| **start_url** | **String** |  | [optional] |
| **max_urls** | **Integer** |  | [optional] |
| **max_depth** | **Integer** |  | [optional] |
| **max_rps** | **Float** |  | [optional] |
| **adaptive_speed** | **Boolean** |  | [optional] |
| **respect_robots_txt** | **Boolean** |  | [optional] |
| **capture_html_archive** | **Boolean** |  | [optional] |
| **domain_verified** | **Boolean** |  | [optional] |
| **domain_verification_method** | **String** |  | [optional] |
| **effective_max_rps** | **Float** |  | [optional] |
| **envelope_used** | **Integer** |  | [optional] |
| **envelope_limit** | **Integer** |  | [optional] |
| **envelope_remaining** | **Integer** |  | [optional] |
| **estimated_max_consumption** | **Integer** |  | [optional] |
| **crawler_configured** | **Boolean** |  | [optional] |
| **envelope** | **Object** |  | [optional] |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::StartSiteCrawl200Response.new(
  project_id: null,
  dry_run: null,
  mode: null,
  render_mode: null,
  max_rendered_urls: null,
  start_url: null,
  max_urls: null,
  max_depth: null,
  max_rps: null,
  adaptive_speed: null,
  respect_robots_txt: null,
  capture_html_archive: null,
  domain_verified: null,
  domain_verification_method: null,
  effective_max_rps: null,
  envelope_used: null,
  envelope_limit: null,
  envelope_remaining: null,
  estimated_max_consumption: null,
  crawler_configured: null,
  envelope: null,
  request_id: null
)
```


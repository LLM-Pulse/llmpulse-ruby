# LLMPulse::StartSiteCrawlRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **start_url** | **String** |  | [optional] |
| **mode** | **String** |  | [optional] |
| **render_mode** | **String** |  | [optional] |
| **max_rendered_urls** | **Integer** |  | [optional] |
| **max_urls** | **Integer** |  | [optional] |
| **max_depth** | **Integer** |  | [optional] |
| **max_rps** | **Float** |  | [optional] |
| **adaptive_speed** | **Boolean** |  | [optional] |
| **respect_robots_txt** | **Boolean** |  | [optional] |
| **capture_html_archive** | **Boolean** |  | [optional] |
| **user_agent** | **String** |  | [optional] |
| **virtual_robots_txt** | **String** |  | [optional] |
| **seed_urls** | **Array&lt;String&gt;** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::StartSiteCrawlRequest.new(
  project_id: null,
  start_url: null,
  mode: null,
  render_mode: null,
  max_rendered_urls: null,
  max_urls: null,
  max_depth: null,
  max_rps: null,
  adaptive_speed: null,
  respect_robots_txt: null,
  capture_html_archive: null,
  user_agent: null,
  virtual_robots_txt: null,
  seed_urls: null
)
```


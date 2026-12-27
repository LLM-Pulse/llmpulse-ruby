# LLMPulse::AgentReadinessPageCheck

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **url** | **String** |  |  |
| **source** | **String** |  |  |
| **status** | **String** |  |  |
| **http_status** | **Integer** |  | [optional] |
| **ttfb_ms** | **Integer** |  | [optional] |
| **js_rendered** | **Boolean** |  |  |
| **failing_check_ids** | **Array&lt;String&gt;** |  |  |
| **failing_checks_count** | **Integer** |  |  |
| **completed_at** | **Time** |  | [optional] |
| **app_url** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentReadinessPageCheck.new(
  id: null,
  url: null,
  source: null,
  status: null,
  http_status: null,
  ttfb_ms: null,
  js_rendered: null,
  failing_check_ids: null,
  failing_checks_count: null,
  completed_at: null,
  app_url: null
)
```


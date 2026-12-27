# LLMPulse::AgentReadinessCheck

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **level** | **Integer** |  |  |
| **category** | **String** |  |  |
| **severity** | **String** |  |  |
| **status** | **String** |  |  |
| **title** | **String** |  | [optional] |
| **detail** | **String** |  | [optional] |
| **failing_pages** | **Array&lt;String&gt;** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentReadinessCheck.new(
  id: null,
  level: null,
  category: null,
  severity: null,
  status: null,
  title: null,
  detail: null,
  failing_pages: null
)
```


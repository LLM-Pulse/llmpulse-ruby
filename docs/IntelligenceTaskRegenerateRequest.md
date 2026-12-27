# LLMPulse::IntelligenceTaskRegenerateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **user_instructions** | **String** | Replaces the instructions of the task | [optional] |
| **existing_content** | **String** | For an update task: replaces the content to rewrite | [optional] |
| **existing_content_url** | **String** | For an update task: replaces the URL to rewrite | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::IntelligenceTaskRegenerateRequest.new(
  project_id: null,
  user_instructions: null,
  existing_content: null,
  existing_content_url: null
)
```


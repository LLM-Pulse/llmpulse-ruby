# LLMPulse::FactCheckFindingFields

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **title** | **String** | What the AI answers say |  |
| **truth** | **String** | What is true, from the brand&#39;s facts | [optional] |
| **topic** | **String** |  |  |
| **severity** | **String** |  |  |
| **status** | **String** |  |  |
| **fixed_at** | **Time** | When someone marked the source of the error fixed | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckFindingFields.new(
  id: null,
  title: null,
  truth: null,
  topic: null,
  severity: null,
  status: null,
  fixed_at: null
)
```


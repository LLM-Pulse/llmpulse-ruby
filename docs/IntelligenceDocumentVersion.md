# LLMPulse::IntelligenceDocumentVersion

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **number** | **Integer** |  |  |
| **name** | **String** |  |  |
| **origin** | **String** | What left the text like this. generated is a generation, hand an edit in the app, agent a change of the document&#39;s agent, api an edit through the API or an AI assistant, restored an earlier version put back, and copy the text a copied document started with |  |
| **author_user_id** | **Integer** |  |  |
| **created_at** | **Time** |  |  |
| **updated_at** | **Time** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::IntelligenceDocumentVersion.new(
  number: null,
  name: null,
  origin: null,
  author_user_id: null,
  created_at: null,
  updated_at: null
)
```


# LLMPulse::IntelligenceDocumentUpdateResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **task_id** | **Integer** |  |  |
| **title** | **String** | Name of the task |  |
| **seo_title** | **String** |  |  |
| **seo_description** | **String** |  |  |
| **revision** | **String** | Which text the document has now, to send back with an edit. Treat it as opaque text |  |
| **edited_at** | **Time** |  |  |
| **version** | **Integer** | Number of the version these blocks belong to; null while nothing has been saved |  |
| **blocks** | [**Array&lt;IntelligenceDocumentBlock&gt;**](IntelligenceDocumentBlock.md) |  |  |
| **request_id** | **String** |  | [optional] |
| **changed** | **Boolean** | Whether the text or the SEO fields changed. blocks holds only the blocks this edit wrote |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::IntelligenceDocumentUpdateResponse.new(
  project_id: null,
  task_id: null,
  title: null,
  seo_title: null,
  seo_description: null,
  revision: 14.k3v9q2,
  edited_at: null,
  version: null,
  blocks: null,
  request_id: null,
  changed: null
)
```


# LLMPulse::IntelligenceTaskCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **task_type** | **String** | Required unless markdown (which takes custom by default) or duplicate_of is sent. product_listing is API-only: it needs product and returns ready-to-apply product page copy | [optional] |
| **prompt_id** | **Integer** | Not used by product_listing; send null or omit it | [optional] |
| **custom_topic** | **String** |  | [optional] |
| **user_instructions** | **String** |  | [optional] |
| **output_language_code** | **String** |  | [optional] |
| **existing_content** | **String** |  | [optional] |
| **existing_content_url** | **String** |  | [optional] |
| **product** | [**IntelligenceTaskProduct**](IntelligenceTaskProduct.md) |  | [optional] |
| **prompt_ids** | **Array&lt;Integer&gt;** | product_listing only: up to 20 project prompts the copy should answer | [optional] |
| **markdown** | **String** | The text of the document, title included, for a task the AI does not write; empty for a blank document. Not with the fields that tell the AI what to write | [optional] |
| **title** | **String** | With markdown or duplicate_of: the name of the task. By default, the first heading of the text or the name of the original | [optional] |
| **seo_title** | **String** | With markdown: title proposed for search results | [optional] |
| **seo_description** | **String** | With markdown: description proposed for search results | [optional] |
| **duplicate_of** | **String** | ID or public_id of the task of the project to copy, with its current text. Its versions are not copied | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::IntelligenceTaskCreateRequest.new(
  project_id: null,
  task_type: null,
  prompt_id: null,
  custom_topic: null,
  user_instructions: null,
  output_language_code: null,
  existing_content: null,
  existing_content_url: null,
  product: null,
  prompt_ids: null,
  markdown: null,
  title: null,
  seo_title: null,
  seo_description: null,
  duplicate_of: null
)
```


# LLMPulse::IntelligenceTaskUpdateResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  | [optional] |
| **public_id** | **String** |  | [optional] |
| **project_id** | **Integer** |  | [optional] |
| **task_type** | **String** |  | [optional] |
| **title** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **prompt_id** | **Integer** |  | [optional] |
| **prompt_text** | **String** |  | [optional] |
| **agentic_mode** | **Boolean** |  | [optional] |
| **custom_topic** | **String** |  | [optional] |
| **user_instructions** | **String** |  | [optional] |
| **output_language_code** | **String** |  | [optional] |
| **word_count** | **Integer** |  | [optional] |
| **result_data** | **Object** | The content as the AI wrote it, once status is completed; null before that. Edits of the document live in document, not here. A product_listing task returns title, summary, description_html (p, ul, ol, li, strong, em, h3 and br only), faq (question and answer pairs), seo_title, seo_description, image_alts (image_id and alt), changes (field and reason) and labels | [optional] |
| **document** | [**IntelligenceTaskDocument**](IntelligenceTaskDocument.md) |  | [optional] |
| **error_message** | **String** |  | [optional] |
| **estimated_time** | **String** |  | [optional] |
| **created_at** | **Time** |  | [optional] |
| **processed_at** | **Time** |  | [optional] |
| **archived_at** | **Time** | When the task was archived; null unless it is | [optional] |
| **published_url** | **String** | Address of the page the text was published as, once someone says it; null until then | [optional] |
| **published_on** | **Date** | Day that page was published | [optional] |
| **manually_edited_at** | **Time** | When the content was last edited by hand; null while the output is as generated | [optional] |
| **edited_by_user_id** | **Integer** | User behind the last manual edit; null for an unedited task or an edit made from an embedded portal | [optional] |
| **result_version** | **String** | Concurrency token for content edits: send it back as result_version on PATCH /intelligence_tasks/{id} so an edit composed before a regeneration is refused with ERR_STALE_CONTENT (409). It is \&quot;0\&quot; until the task first completes, then changes each time a generation or regeneration replaces result_data, never on a manual edit or a revert. Treat it as opaque text | [optional] |
| **cms_drafts** | [**Array&lt;CmsPublication&gt;**](CmsPublication.md) | Drafts sent from this task to the connected WordPress site, newest first (up to 10). Only GET /intelligence_tasks/{id} returns it, and never on a white-label portal host | [optional] |
| **request_id** | **String** |  | [optional] |
| **changed_paths** | **Array&lt;String&gt;** | Paths whose text actually changed; empty when every value matched the stored text | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::IntelligenceTaskUpdateResponse.new(
  id: null,
  public_id: null,
  project_id: null,
  task_type: null,
  title: null,
  status: null,
  prompt_id: null,
  prompt_text: null,
  agentic_mode: null,
  custom_topic: null,
  user_instructions: null,
  output_language_code: null,
  word_count: null,
  result_data: null,
  document: null,
  error_message: null,
  estimated_time: null,
  created_at: null,
  processed_at: null,
  archived_at: null,
  published_url: null,
  published_on: null,
  manually_edited_at: null,
  edited_by_user_id: null,
  result_version: 1775642580,
  cms_drafts: null,
  request_id: null,
  changed_paths: null
)
```


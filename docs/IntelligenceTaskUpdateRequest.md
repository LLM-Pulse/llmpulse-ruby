# LLMPulse::IntelligenceTaskUpdateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **title** | **String** | New name of the task. The heading of its text stays as it is | [optional] |
| **archived** | **Boolean** | true archives the task, false brings an archived one back | [optional] |
| **published_url** | **String** | Address of the page the text was published as, on any site. From then on page_citations in GET /intelligence_tasks/{id} counts the AI answers citing it. Empty stops counting | [optional] |
| **published_on** | **Date** | Day that page was published, not in the future. Today for a new address sent without it | [optional] |
| **edits** | **Hash&lt;String, String&gt;** | Dotted result_data paths (title, sections.0.content, key_points.2) mapped to their replacement text. Only string fields that already exist are editable; sections cannot be added or removed. | [optional] |
| **result_version** | **String** | Optional. The result_version of the task as last read. When sent, the edit is refused with ERR_STALE_CONTENT (409) and nothing is written if the task was regenerated since. Omitted, null or empty, the edits apply to whatever the task holds now | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::IntelligenceTaskUpdateRequest.new(
  project_id: null,
  title: null,
  archived: null,
  published_url: https://example.com/blog/ai-visibility,
  published_on: null,
  edits: {&quot;title&quot;:&quot;How to measure AI visibility in 2026&quot;,&quot;sections.0.content&quot;:&quot;AI visibility is the share of AI answers that mention your brand.&quot;},
  result_version: 1775642580
)
```


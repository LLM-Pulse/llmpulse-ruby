# LLMPulse::PromptRecord

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **prompt_text** | **String** |  |  |
| **collection_id** | **Integer** | Primary tag, when the prompt has one |  |
| **collection_ids** | **Array&lt;Integer&gt;** | Every tag the prompt belongs to |  |
| **tags** | [**Array&lt;TagRef&gt;**](TagRef.md) |  |  |
| **country_code** | **String** |  |  |
| **language_code** | **String** |  |  |
| **location** | [**TrackingLocation**](TrackingLocation.md) |  | [optional] |
| **location_id** | **Integer** | Saved tracking location ID, or null for country-level prompts | [optional] |
| **location_label** | **String** | Saved tracking location label, or null for country-level prompts | [optional] |
| **location_kind** | **String** | Saved tracking location kind (city, neighborhood or point), or null for country-level prompts | [optional] |
| **prompt_type** | **String** | Search intent: informational, navigational, commercial or transactional. Null until the prompt is classified |  |
| **brand_kind** | **String** | Brand focus: brand, brand_other or non_brand. Null until the prompt is classified |  |
| **last_executed_at** | **Time** | Null until the prompt has run |  |
| **tracked** | **Boolean** | Whether scheduled runs include this prompt. False when its project is paused or beyond the plan&#39;s project limit, when the prompt is beyond the plan&#39;s prompt limit (the oldest prompts up to the limit run), or when none of the account&#39;s enabled AI models support its saved location |  |
| **untracked_reason** | **String** | Why tracked is false: pitch_project, paused, project_limit, prompt_limit or location_pending. Null when tracked |  |
| **app_url** | **String** | Opens this prompt in the app. The link names its project, so it opens there for any user with access to that project |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::PromptRecord.new(
  id: null,
  prompt_text: null,
  collection_id: null,
  collection_ids: null,
  tags: null,
  country_code: null,
  language_code: null,
  location: null,
  location_id: null,
  location_label: null,
  location_kind: null,
  prompt_type: null,
  brand_kind: null,
  last_executed_at: null,
  tracked: null,
  untracked_reason: null,
  app_url: null
)
```


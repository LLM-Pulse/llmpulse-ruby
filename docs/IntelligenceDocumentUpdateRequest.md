# LLMPulse::IntelligenceDocumentUpdateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **revision** | **String** | The revision as last read. When sent, the edit is refused with ERR_STALE_CONTENT (409) if what it changes has changed since | [optional] |
| **changes** | [**Array&lt;IntelligenceDocumentUpdateRequestChangesInner&gt;**](IntelligenceDocumentUpdateRequestChangesInner.md) | Edits of single blocks. replace and delete take id; insert puts markdown after the block in after (\&quot;start\&quot; for the top, the end without it) | [optional] |
| **markdown** | **String** | The whole new text, title included. Not with changes | [optional] |
| **seo_title** | **String** | Empty clears it | [optional] |
| **seo_description** | **String** | Empty clears it | [optional] |
| **restore_version** | **Integer** | Number of the version to put back, as a new version. Not with other text | [optional] |
| **version_name** | **String** | Name for the version this edit leaves, or for the one in version. Empty clears it | [optional] |
| **version** | **Integer** | Number of the version version_name names | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::IntelligenceDocumentUpdateRequest.new(
  project_id: null,
  revision: 14.k3v9q2,
  changes: [{&quot;op&quot;:&quot;replace&quot;,&quot;id&quot;:&quot;b4&quot;,&quot;markdown&quot;:&quot;AI visibility is the share of AI answers that mention your brand.&quot;},{&quot;op&quot;:&quot;insert&quot;,&quot;after&quot;:&quot;b4&quot;,&quot;markdown&quot;:&quot;## How to measure it&quot;}],
  markdown: null,
  seo_title: null,
  seo_description: null,
  restore_version: null,
  version_name: null,
  version: null
)
```


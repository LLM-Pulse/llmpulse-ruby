# LLMPulse::IntelligenceTaskDocument

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **title** | **String** | The first heading of the text, or the document&#39;s name when it has none |  |
| **seo_title** | **String** | Title proposed for search results |  |
| **seo_description** | **String** | Description proposed for search results |  |
| **markdown** | **String** | The whole text as Markdown, title included. A chart with the project&#39;s data comes as a table of its figures at the time of the request |  |
| **html** | **String** | The same text as HTML without scripts, styles or images. The MCP tools leave it out | [optional] |
| **revision** | **String** | Which text this is. Send it with PATCH /intelligence_tasks/{id}/document to have the edit refused when the text has changed since. Treat it as opaque text |  |
| **edited_at** | **Time** | When someone last edited the document; null while the text is as generated |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::IntelligenceTaskDocument.new(
  title: null,
  seo_title: null,
  seo_description: null,
  markdown: null,
  html: null,
  revision: 14.k3v9q2,
  edited_at: null
)
```


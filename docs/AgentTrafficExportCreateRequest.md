# LLMPulse::AgentTrafficExportCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **dataset** | **String** |  | [optional][default to &#39;per_url&#39;] |
| **file_format** | **String** |  | [optional][default to &#39;csv.gz&#39;] |
| **range** | **Integer** |  | [optional] |
| **from** | **Date** |  | [optional] |
| **to** | **Date** |  | [optional] |
| **bot** | **String** |  | [optional] |
| **company** | **String** |  | [optional] |
| **bot_category** | **String** |  | [optional] |
| **host** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **verified_only** | **Boolean** |  | [optional][default to false] |
| **active_pages_only** | **Boolean** |  | [optional][default to false] |
| **path** | **String** |  | [optional] |
| **path_match** | **String** |  | [optional][default to &#39;contains&#39;] |
| **dimension** | **String** |  | [optional] |
| **segment** | **String** |  | [optional] |
| **inline** | **Boolean** |  | [optional][default to false] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficExportCreateRequest.new(
  project_id: null,
  dataset: null,
  file_format: null,
  range: null,
  from: null,
  to: null,
  bot: null,
  company: null,
  bot_category: null,
  host: null,
  status: null,
  verified_only: null,
  active_pages_only: null,
  path: null,
  path_match: null,
  dimension: null,
  segment: null,
  inline: null
)
```


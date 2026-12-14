# LLMPulse::RunSiteCrawlExtractions200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run_id** | **Integer** |  |  |
| **ok** | **Boolean** |  | [optional] |
| **pages_scanned** | **Integer** |  | [optional] |
| **matches_extracted** | **Integer** |  | [optional] |
| **rows_written** | **Integer** |  | [optional] |
| **artifact_key** | **String** |  | [optional] |
| **samples** | **Array&lt;Object&gt;** |  | [optional] |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::RunSiteCrawlExtractions200Response.new(
  project_id: null,
  run_id: null,
  ok: null,
  pages_scanned: null,
  matches_extracted: null,
  rows_written: null,
  artifact_key: null,
  samples: null,
  request_id: null
)
```


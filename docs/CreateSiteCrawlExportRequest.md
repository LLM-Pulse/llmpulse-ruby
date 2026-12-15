# LLMPulse::CreateSiteCrawlExportRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **dataset** | **String** |  | [optional][default to &#39;urls&#39;] |
| **file_format** | **String** |  | [optional][default to &#39;csv.gz&#39;] |
| **filter_groups** | **Array&lt;Array&lt;Object&gt;&gt;** |  | [optional] |
| **preset** | **String** |  | [optional] |
| **issue_code** | **String** |  | [optional] |
| **search** | **String** |  | [optional] |
| **dimension_id** | **Integer** |  | [optional] |
| **segment** | **String** |  | [optional] |
| **select** | **Array&lt;String&gt;** |  | [optional] |
| **include_extractions** | **Boolean** |  | [optional][default to false] |
| **inline** | **Boolean** |  | [optional][default to false] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::CreateSiteCrawlExportRequest.new(
  project_id: null,
  dataset: null,
  file_format: null,
  filter_groups: null,
  preset: null,
  issue_code: null,
  search: null,
  dimension_id: null,
  segment: null,
  select: null,
  include_extractions: null,
  inline: null
)
```


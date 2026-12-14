# LLMPulse::CreateSiteCrawlExportRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **dataset** | **String** |  | [optional][default to &#39;urls&#39;] |
| **file_format** | **String** |  | [optional][default to &#39;csv.gz&#39;] |
| **filter_groups** | **Array&lt;Array&lt;Object&gt;&gt;** |  | [optional] |
| **preset** | **String** |  | [optional] |
| **search** | **String** |  | [optional] |
| **select** | **Array&lt;String&gt;** |  | [optional] |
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
  search: null,
  select: null,
  inline: null
)
```


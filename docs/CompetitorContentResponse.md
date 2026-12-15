# LLMPulse::CompetitorContentResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **page** | **Integer** |  |  |
| **per_page** | **Integer** |  |  |
| **total** | **Integer** | Rows matching the filters across every page |  |
| **request_id** | **String** |  |  |
| **from** | **Date** |  |  |
| **to** | **Date** |  |  |
| **competitor_id** | **Integer** |  |  |
| **cited** | **Boolean** |  |  |
| **kpis** | [**CompetitorContentKpis**](CompetitorContentKpis.md) |  |  |
| **competitors** | [**Array&lt;CompetitorContentSiteStatus&gt;**](CompetitorContentSiteStatus.md) |  |  |
| **total_pages** | **Integer** |  |  |
| **data** | [**Array&lt;CompetitorContentPage&gt;**](CompetitorContentPage.md) |  |  |
| **app_url** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::CompetitorContentResponse.new(
  project_id: null,
  page: null,
  per_page: null,
  total: null,
  request_id: null,
  from: null,
  to: null,
  competitor_id: null,
  cited: null,
  kpis: null,
  competitors: null,
  total_pages: null,
  data: null,
  app_url: null
)
```


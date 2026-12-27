# LLMPulse::IntelligencePageCitations

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **counted_from** | **Date** | First day counted, the one after published_on; at most the last six months |  |
| **cited_answers** | **Integer** | Answers since counted_from that cite the page. An answer counts once |  |
| **answers** | **Integer** | All the answers since counted_from. 0 until the first ones arrive |  |
| **citation_rate** | **Float** | cited_answers as a percentage of answers; null without answers |  |
| **first_cited_on** | **Date** | Day of the first of those answers; null while none cites it |  |
| **by_model** | [**Array&lt;IntelligencePageCitationsByModelInner&gt;**](IntelligencePageCitationsByModelInner.md) |  |  |
| **granularity** | **String** | What each entry of over_time covers: week, or month for projects tracked monthly |  |
| **over_time** | [**Array&lt;IntelligencePageCitationsOverTimeInner&gt;**](IntelligencePageCitationsOverTimeInner.md) | Answers citing the page, by the first day of each week or month with answers, those of before included when some cited it then |  |
| **before** | [**IntelligencePageCitationsBefore**](IntelligencePageCitationsBefore.md) |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::IntelligencePageCitations.new(
  counted_from: null,
  cited_answers: null,
  answers: null,
  citation_rate: null,
  first_cited_on: null,
  by_model: null,
  granularity: null,
  over_time: null,
  before: null
)
```


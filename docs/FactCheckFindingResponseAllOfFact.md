# LLMPulse::FactCheckFindingResponseAllOfFact

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **statement** | **String** |  |  |
| **topic** | **String** |  |  |
| **status** | **String** | active (in use), conflict (waiting for the team to pick a side), off (turned off by the team); a finding&#39;s fact may also be superseded or rejected |  |
| **period** | **String** | The period a fact sheet&#39;s figure covers; null for a fact that is simply true now and for every fact read from the website | [optional] |
| **origin** | **String** | site or verification: read from the brand&#39;s website; customer_choice, customer_edit, manual: set by the brand&#39;s team |  |
| **team** | **Boolean** | Set by the brand&#39;s team rather than read from the site |  |
| **source_url** | **String** |  | [optional] |
| **observed_on** | **Date** | When the site was read for it | [optional] |
| **original_statement** | **String** | The site&#39;s wording, when the team reworded the fact | [optional] |
| **conflict_key** | **String** | Groups a conflict&#39;s options (the team&#39;s fact and what the site says against it) | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckFindingResponseAllOfFact.new(
  id: null,
  statement: null,
  topic: null,
  status: null,
  period: null,
  origin: null,
  team: null,
  source_url: null,
  observed_on: null,
  original_statement: null,
  conflict_key: null
)
```


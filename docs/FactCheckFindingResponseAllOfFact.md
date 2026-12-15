# LLMPulse::FactCheckFindingResponseAllOfFact

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **statement** | **String** |  |  |
| **topic** | **String** |  |  |
| **status** | **String** |  |  |
| **period** | **String** |  | [optional] |
| **origin** | **String** |  |  |
| **team** | **Boolean** |  |  |
| **source_url** | **String** |  | [optional] |
| **observed_on** | **Date** |  | [optional] |
| **original_statement** | **String** |  | [optional] |
| **conflict_key** | **String** |  | [optional] |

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


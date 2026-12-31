# LLMPulse::CreateOnDemandBatchRequestCompetitorsInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  | [optional] |
| **domains** | **Array&lt;String&gt;** | Domains whose citations count as this competitor&#39;s, matched like the brand&#39;s &#x60;domains&#x60;. Only the first 10 are used. | [optional] |
| **aliases** | **Array&lt;String&gt;** | Other names of the competitor. Only the first 10 are used; any others are dropped without an error. | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::CreateOnDemandBatchRequestCompetitorsInner.new(
  name: null,
  domains: null,
  aliases: null
)
```


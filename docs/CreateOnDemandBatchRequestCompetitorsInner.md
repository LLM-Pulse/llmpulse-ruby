# LLMPulse::CreateOnDemandBatchRequestCompetitorsInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  | [optional] |
| **domains** | **Array&lt;String&gt;** | Domains whose citations count as this competitor&#39;s, matched like the brand&#39;s &#x60;domains&#x60;. | [optional] |
| **aliases** | **Array&lt;String&gt;** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::CreateOnDemandBatchRequestCompetitorsInner.new(
  name: null,
  domains: null,
  aliases: null
)
```


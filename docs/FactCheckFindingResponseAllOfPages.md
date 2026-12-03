# LLMPulse::FactCheckFindingResponseAllOfPages

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** |  | [optional] |
| **domain** | **String** |  | [optional] |
| **title** | **String** |  | [optional] |
| **ownership** | **String** |  | [optional] |
| **verdict** | **String** | states_wrong: the page states the error; both: it states the error and the truth | [optional] |
| **cited_in** | **Integer** | Answers that cite the page next to the error | [optional] |
| **quote** | **String** |  | [optional] |
| **action** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckFindingResponseAllOfPages.new(
  url: null,
  domain: null,
  title: null,
  ownership: null,
  verdict: null,
  cited_in: null,
  quote: null,
  action: null
)
```


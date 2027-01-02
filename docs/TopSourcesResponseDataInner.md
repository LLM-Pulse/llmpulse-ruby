# LLMPulse::TopSourcesResponseDataInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain** | **String** |  | [optional] |
| **site_kind** | **String** | Domain site kind; null until classified | [optional] |
| **owner_type** | **String** | Domain owner type; null until classified | [optional] |
| **total_responses** | **Integer** |  | [optional] |
| **avg_visibility** | **Float** |  | [optional] |
| **avg_mention_rate** | **Float** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::TopSourcesResponseDataInner.new(
  domain: null,
  site_kind: null,
  owner_type: null,
  total_responses: null,
  avg_visibility: null,
  avg_mention_rate: null
)
```


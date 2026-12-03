# LLMPulse::FactCheckSheetRef

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **name** | **String** |  |  |
| **period** | **String** | The period its facts cover, such as 9M 2026; null when its facts are simply true now | [optional] |
| **status** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckSheetRef.new(
  id: null,
  name: null,
  period: null,
  status: null
)
```


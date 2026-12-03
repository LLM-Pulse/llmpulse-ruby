# LLMPulse::FactCheckFixWindow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **checked** | **Integer** | Answers checked in that span | [optional] |
| **share** | **Float** | Percentage of them that repeat the finding; null when none was checked | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckFixWindow.new(
  checked: null,
  share: null
)
```


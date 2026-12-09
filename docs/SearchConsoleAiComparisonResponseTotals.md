# LLMPulse::SearchConsoleAiComparisonResponseTotals

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **overall** | [**SearchConsoleMetrics**](SearchConsoleMetrics.md) |  | [optional] |
| **generative_ai** | [**SearchConsoleAiMetrics**](SearchConsoleAiMetrics.md) |  | [optional] |
| **classic** | [**SearchConsoleAiMetrics**](SearchConsoleAiMetrics.md) |  | [optional] |
| **ai_share** | [**SearchConsoleAiShare**](SearchConsoleAiShare.md) |  | [optional] |
| **ctr_diff_pp** | **Float** |  | [optional] |
| **ctr_ratio** | **Float** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::SearchConsoleAiComparisonResponseTotals.new(
  overall: null,
  generative_ai: null,
  classic: null,
  ai_share: null,
  ctr_diff_pp: null,
  ctr_ratio: null
)
```


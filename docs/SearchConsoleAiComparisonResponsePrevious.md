# LLMPulse::SearchConsoleAiComparisonResponsePrevious

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **from** | **Date** |  | [optional] |
| **to** | **Date** |  | [optional] |
| **overall** | [**SearchConsoleMetrics**](SearchConsoleMetrics.md) |  | [optional] |
| **generative_ai** | [**SearchConsoleAiMetrics**](SearchConsoleAiMetrics.md) |  | [optional] |
| **classic** | [**SearchConsoleAiMetrics**](SearchConsoleAiMetrics.md) |  | [optional] |
| **ai_share** | [**SearchConsoleAiShare**](SearchConsoleAiShare.md) |  | [optional] |
| **deltas** | [**SearchConsoleAiComparisonResponsePreviousDeltas**](SearchConsoleAiComparisonResponsePreviousDeltas.md) |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::SearchConsoleAiComparisonResponsePrevious.new(
  from: null,
  to: null,
  overall: null,
  generative_ai: null,
  classic: null,
  ai_share: null,
  deltas: null
)
```


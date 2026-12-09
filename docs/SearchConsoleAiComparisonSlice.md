# LLMPulse::SearchConsoleAiComparisonSlice

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **key** | **String** |  | [optional] |
| **overall_impressions** | **Integer** |  | [optional] |
| **overall_clicks** | **Integer** |  | [optional] |
| **overall_ctr** | **Float** |  | [optional] |
| **position** | **Float** |  | [optional] |
| **ai_impressions** | **Integer** |  | [optional] |
| **ai_clicks** | **Integer** |  | [optional] |
| **ai_ctr** | **Float** |  | [optional] |
| **classic_impressions** | **Integer** |  | [optional] |
| **classic_clicks** | **Integer** |  | [optional] |
| **classic_ctr** | **Float** |  | [optional] |
| **ai_impressions_pct** | **Float** |  | [optional] |
| **ai_clicks_pct** | **Float** |  | [optional] |
| **ctr_diff_pp** | **Float** | Generative AI CTR minus Classic CTR in percentage points | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::SearchConsoleAiComparisonSlice.new(
  key: null,
  overall_impressions: null,
  overall_clicks: null,
  overall_ctr: null,
  position: null,
  ai_impressions: null,
  ai_clicks: null,
  ai_ctr: null,
  classic_impressions: null,
  classic_clicks: null,
  classic_ctr: null,
  ai_impressions_pct: null,
  ai_clicks_pct: null,
  ctr_diff_pp: null
)
```


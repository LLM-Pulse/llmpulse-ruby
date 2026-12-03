# LLMPulse::LocationMetricsItem

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **location** | [**LocationMetricsLocation**](LocationMetricsLocation.md) |  | [optional] |
| **answers** | **Integer** |  | [optional] |
| **mentions** | **Integer** |  | [optional] |
| **mention_rate** | **Float** |  | [optional] |
| **country_baseline_mention_rate** | **Float** |  | [optional] |
| **delta_vs_country_pp** | **Float** |  | [optional] |
| **ai_visibility_score** | **Float** |  | [optional] |
| **avg_position** | **Float** |  | [optional] |
| **leader** | [**LocationMetricsLeader**](LocationMetricsLeader.md) |  | [optional] |
| **models_asked** | **Array&lt;String&gt;** |  | [optional] |
| **models_enabled_count** | **Integer** |  | [optional] |
| **by_model** | [**Array&lt;LocationMetricsByModel&gt;**](LocationMetricsByModel.md) |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::LocationMetricsItem.new(
  location: null,
  answers: null,
  mentions: null,
  mention_rate: null,
  country_baseline_mention_rate: null,
  delta_vs_country_pp: null,
  ai_visibility_score: null,
  avg_position: null,
  leader: null,
  models_asked: null,
  models_enabled_count: null,
  by_model: null
)
```


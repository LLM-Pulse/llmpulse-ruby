# LLMPulse::LocationMetricsKpis

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **locations_tracked** | **Integer** |  | [optional] |
| **country_baseline** | **Float** |  | [optional] |
| **strongest** | [**LocationMetricsKpiHighlight**](LocationMetricsKpiHighlight.md) |  | [optional] |
| **weakest** | [**LocationMetricsKpiHighlight**](LocationMetricsKpiHighlight.md) |  | [optional] |
| **leading_count** | **Integer** |  | [optional] |
| **leading_total** | **Integer** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::LocationMetricsKpis.new(
  locations_tracked: null,
  country_baseline: null,
  strongest: null,
  weakest: null,
  leading_count: null,
  leading_total: null
)
```


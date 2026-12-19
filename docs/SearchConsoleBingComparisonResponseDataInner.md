# LLMPulse::SearchConsoleBingComparisonResponseDataInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **key** | **String** | The page URL or the query as Google writes it (as Bing does on a row only Bing lists) | [optional] |
| **presence** | **String** |  | [optional] |
| **clicks** | **Integer** | Google and Bing clicks summed | [optional] |
| **google_clicks** | **Integer** |  | [optional] |
| **google_impressions** | **Integer** |  | [optional] |
| **google_position** | **Float** | Google average position (lower is better) | [optional] |
| **bing_clicks** | **Integer** |  | [optional] |
| **bing_impressions** | **Integer** |  | [optional] |
| **bing_position** | **Float** | Bing average position when shown, weighted by impressions (lower is better) | [optional] |
| **bing_share** | **Float** | Bing&#39;s part (0..1) of the row&#39;s clicks. Null when Bing does not list it or it has no clicks. | [optional] |
| **leader** | **String** | The engine ranking the row at least one position higher; null when both rank within one position or one engine does not list it | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::SearchConsoleBingComparisonResponseDataInner.new(
  key: null,
  presence: null,
  clicks: null,
  google_clicks: null,
  google_impressions: null,
  google_position: null,
  bing_clicks: null,
  bing_impressions: null,
  bing_position: null,
  bing_share: null,
  leader: null
)
```


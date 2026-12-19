# LLMPulse::ProjectDetailsAllOfBingWebmaster

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** |  | [optional] |
| **site** | **String** | The connected site (e.g. https://example.com/), null when not connected | [optional] |
| **last_synced_at** | **Time** | When that site last synced, null before its first sync | [optional] |
| **sites** | [**Array&lt;ProjectDetailsAllOfBingWebmasterSites&gt;**](ProjectDetailsAllOfBingWebmasterSites.md) | Every connected site, primary first; the values the site parameter of /bing_webmaster and /search_console/bing_comparison takes. Empty when none is connected. | [optional] |
| **connect_url** | **String** | The in-app page where the site is connected or reconnected (Preferences &gt; Project Settings &gt; Connections) | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::ProjectDetailsAllOfBingWebmaster.new(
  status: null,
  site: null,
  last_synced_at: null,
  sites: null,
  connect_url: null
)
```


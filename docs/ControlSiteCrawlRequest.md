# LLMPulse::ControlSiteCrawlRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **action** | **String** |  |  |
| **max_rps** | **Float** |  | [optional] |
| **finalize_partial** | **Boolean** |  | [optional][default to true] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::ControlSiteCrawlRequest.new(
  project_id: null,
  action: null,
  max_rps: null,
  finalize_partial: null
)
```


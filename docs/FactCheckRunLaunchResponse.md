# LLMPulse::FactCheckRunLaunchResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **run** | [**FactCheckRun**](FactCheckRun.md) |  |  |
| **quota** | [**FactCheckQuota**](FactCheckQuota.md) |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::FactCheckRunLaunchResponse.new(
  project_id: null,
  run: null,
  quota: null,
  request_id: null
)
```


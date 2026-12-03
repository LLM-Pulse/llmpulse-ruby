# LLMPulse::LocationDeleteResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **deleted** | **Boolean** |  |  |
| **id** | **Integer** |  |  |
| **label** | **String** |  |  |
| **deleted_prompts_count** | **Integer** | Number of prompts deleted alongside the location (0 unless delete_prompts&#x3D;true) |  |
| **request_id** | **String** |  |  |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::LocationDeleteResponse.new(
  project_id: null,
  deleted: null,
  id: null,
  label: null,
  deleted_prompts_count: null,
  request_id: null
)
```


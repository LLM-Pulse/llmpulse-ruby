# LLMPulse::AgentTrafficExportResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  | [optional] |
| **export_id** | **String** |  | [optional] |
| **project_id** | **Integer** |  | [optional] |
| **dataset** | **String** |  | [optional] |
| **format** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **rows_exported** | **Integer** |  | [optional] |
| **file_bytes** | **Integer** |  | [optional] |
| **download_url** | **String** |  | [optional] |
| **expires_at** | **Time** |  | [optional] |
| **error_message** | **String** |  | [optional] |
| **created_at** | **Time** |  | [optional] |
| **request_id** | **String** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::AgentTrafficExportResponse.new(
  id: null,
  export_id: null,
  project_id: null,
  dataset: null,
  format: null,
  status: null,
  rows_exported: null,
  file_bytes: null,
  download_url: null,
  expires_at: null,
  error_message: null,
  created_at: null,
  request_id: null
)
```


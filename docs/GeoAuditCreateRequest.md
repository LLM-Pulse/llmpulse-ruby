# LLMPulse::GeoAuditCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** |  |  |
| **target** | **String** | The page URL to audit |  |
| **audit_types** | **Array&lt;String&gt;** | One or more creatable audit types (content_readiness, discoverability); each becomes its own audit and starts its first run. Site-wide readiness, robots.txt, crawlability and schema are retired from GEO Audits and live under /agent_readiness |  |
| **cadence** | **String** | once (default). Creatable audit types run once only; weekly and monthly cadences are rejected with 422 ERR_INVALID_PARAM | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::GeoAuditCreateRequest.new(
  project_id: null,
  target: null,
  audit_types: null,
  cadence: null
)
```


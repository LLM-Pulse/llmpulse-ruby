# LLMPulse::CreateOnDemandBatchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **prompts** | **Array&lt;String&gt;** | Non-empty array of prompt strings to execute. |  |
| **models** | **Array&lt;String&gt;** | Non-empty array of AI models to execute for each prompt. |  |
| **runs** | **Integer** | Independent executions per prompt and model (1 to 10, default 1). | [optional] |
| **country_code** | **String** | 2-letter ISO country code (default US). | [optional] |
| **language_code** | **String** | ISO language code such as &#x60;en&#x60; (default), &#x60;es&#x60; or &#x60;pt-br&#x60;. Only Google AI Mode, Google AI Overviews, Gemini, Claude, DeepSeek and Mistral use it, and Grok when the batch has a location; the other models answer in the language of the prompt. | [optional] |
| **project_id** | **Integer** | Optional project ID to run brand and competitor mention detection against the project&#39;s configured matchers. | [optional] |
| **location_id** | **Integer** | Optional saved tracking location ID belonging to project_id. | [optional] |
| **location** | [**CreateOnDemandBatchRequestLocation**](CreateOnDemandBatchRequestLocation.md) |  | [optional] |
| **brand** | [**CreateOnDemandBatchRequestBrand**](CreateOnDemandBatchRequestBrand.md) |  | [optional] |
| **competitors** | [**Array&lt;CreateOnDemandBatchRequestCompetitorsInner&gt;**](CreateOnDemandBatchRequestCompetitorsInner.md) | Optional stateless list of up to 25 competitors for mention matching (REST also accepts plain strings). Cannot be combined with project_id. | [optional] |
| **webhook_url** | **String** | Optional public HTTPS URL notified when the batch finishes, signed with the &#x60;webhook_secret&#x60; returned by this call. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | Optional custom JSON object echoed back on batch reads and webhooks (max 8 KB). | [optional] |
| **idempotency_key** | **String** | Optional idempotency key if not passed in the Idempotency-Key header. | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::CreateOnDemandBatchRequest.new(
  prompts: null,
  models: null,
  runs: null,
  country_code: null,
  language_code: null,
  project_id: null,
  location_id: null,
  location: null,
  brand: null,
  competitors: null,
  webhook_url: null,
  metadata: null,
  idempotency_key: null
)
```


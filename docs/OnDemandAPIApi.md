# LLMPulse::OnDemandAPIApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_on_demand_batch**](OnDemandAPIApi.md#create_on_demand_batch) | **POST** /on_demand/batches | Create an On-Demand batch |
| [**get_on_demand_batch**](OnDemandAPIApi.md#get_on_demand_batch) | **GET** /on_demand/batches/{id} | Get an On-Demand batch |
| [**get_on_demand_batch_results**](OnDemandAPIApi.md#get_on_demand_batch_results) | **GET** /on_demand/batches/{id}/results | Get On-Demand batch results |
| [**get_on_demand_credits**](OnDemandAPIApi.md#get_on_demand_credits) | **GET** /on_demand/credits | Get On-Demand credit balance and model catalog |
| [**list_on_demand_batches**](OnDemandAPIApi.md#list_on_demand_batches) | **GET** /on_demand/batches | List On-Demand batches |


## create_on_demand_batch

> <OnDemandBatchCreated> create_on_demand_batch(create_on_demand_batch_request, opts)

Create an On-Demand batch

Submits a batch of 1 to 1,000 prompt executions (`prompts × models × runs`) across any supported AI models without creating tracked project prompts. Atomically reserves monthly On-Demand credits, dispatches items asynchronously, refunds failed or unanswered items automatically, and notifies an optional `webhook_url` and any project `on_demand_batch.completed` webhook subscriptions upon completion. The `webhook_url` callback is a POST with the `{event, occurred_at, project_id, batch_id, data}` body and the `X-LLMPulse-Event`, `X-LLMPulse-Delivery` and `X-LLMPulse-Signature` headers; verify the signature with the `webhook_secret` returned by this call. A callback that does not answer 2xx is tried again, up to 5 attempts in total over about 7 minutes. Supply an `Idempotency-Key` header (or `idempotency_key` body field) to safely deduplicate retries; a replay returns `200 OK` with `replayed=true`. Requires a `read_write` account-wide API key, the Scale plan or above with the On-Demand API switched on for the account by our team, and On-Demand credits. Besides a read-only key, a 403 answers an account without the On-Demand API (`ERR_PLAN_REQUIRED`), a project-scoped key (`ERR_KEY_PROJECT_SCOPED`), a team member without the On-Demand API permission (`ERR_INSUFFICIENT_PERMISSION`) and a white-label portal host (`ERR_INTEGRATION_UNAVAILABLE`). Past 60 write requests a minute per key, the call answers 429 (`ERR_RATE_LIMITED`) with `Retry-After`.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::OnDemandAPIApi.new
create_on_demand_batch_request = LLMPulse::CreateOnDemandBatchRequest.new({prompts: ['prompts_example'], models: ['chatgpt']}) # CreateOnDemandBatchRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Optional idempotency key (1-128 chars) to deduplicate retried submissions safely.
}

begin
  # Create an On-Demand batch
  result = api_instance.create_on_demand_batch(create_on_demand_batch_request, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->create_on_demand_batch: #{e}"
end
```

#### Using the create_on_demand_batch_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OnDemandBatchCreated>, Integer, Hash)> create_on_demand_batch_with_http_info(create_on_demand_batch_request, opts)

```ruby
begin
  # Create an On-Demand batch
  data, status_code, headers = api_instance.create_on_demand_batch_with_http_info(create_on_demand_batch_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OnDemandBatchCreated>
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->create_on_demand_batch_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_on_demand_batch_request** | [**CreateOnDemandBatchRequest**](CreateOnDemandBatchRequest.md) |  |  |
| **idempotency_key** | **String** | Optional idempotency key (1-128 chars) to deduplicate retried submissions safely. | [optional] |

### Return type

[**OnDemandBatchCreated**](OnDemandBatchCreated.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_on_demand_batch

> <GetOnDemandBatch200Response> get_on_demand_batch(id)

Get an On-Demand batch

Returns the current status, item progress counts, credit accounting (reserved, charged, refunded), metadata, and timestamps of one On-Demand batch. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::OnDemandAPIApi.new
id = 56 # Integer | 

begin
  # Get an On-Demand batch
  result = api_instance.get_on_demand_batch(id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->get_on_demand_batch: #{e}"
end
```

#### Using the get_on_demand_batch_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetOnDemandBatch200Response>, Integer, Hash)> get_on_demand_batch_with_http_info(id)

```ruby
begin
  # Get an On-Demand batch
  data, status_code, headers = api_instance.get_on_demand_batch_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetOnDemandBatch200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->get_on_demand_batch_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |

### Return type

[**GetOnDemandBatch200Response**](GetOnDemandBatch200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_on_demand_batch_results

> <GetOnDemandBatchResults200Response> get_on_demand_batch_results(id, opts)

Get On-Demand batch results

Returns paginated item-level results for one On-Demand batch, including raw AI answers, cited URLs, query fan-outs, shopping products, local businesses, ads, optional brand/competitor mention analysis, and per-item credit settlement state. Supports `output=flat` and `output=csv`. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::OnDemandAPIApi.new
id = 56 # Integer | 
opts = {
  model: 'chatgpt', # String | Filter results to one AI model.
  status: 'pending', # String | Filter results by item execution status.
  page: 56, # Integer | 
  per_page: 56, # Integer | Max 100 (default 50).
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Get On-Demand batch results
  result = api_instance.get_on_demand_batch_results(id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->get_on_demand_batch_results: #{e}"
end
```

#### Using the get_on_demand_batch_results_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetOnDemandBatchResults200Response>, Integer, Hash)> get_on_demand_batch_results_with_http_info(id, opts)

```ruby
begin
  # Get On-Demand batch results
  data, status_code, headers = api_instance.get_on_demand_batch_results_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetOnDemandBatchResults200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->get_on_demand_batch_results_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **model** | **String** | Filter results to one AI model. | [optional] |
| **status** | **String** | Filter results by item execution status. | [optional] |
| **page** | **Integer** |  | [optional] |
| **per_page** | **Integer** | Max 100 (default 50). | [optional] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**GetOnDemandBatchResults200Response**](GetOnDemandBatchResults200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_on_demand_credits

> <GetOnDemandCredits200Response> get_on_demand_credits

Get On-Demand credit balance and model catalog

Returns the account's On-Demand API credit balance (enabled status, allowance, used, reserved, remaining, overage and soft-cap flag) together with the full catalog of supported AI models and their credit multipliers (1x core, 2x commerce, 4x premium). Credits come from two sources, and the totals add both. Credit-pack credits belong to the current billing period of the pack subscription (`pack_period_start` to `pack_period_end`, one month at a time for a yearly pack). A pack bought partway through a period gets the share of the period left. Credits agreed with sales (`monthly_allowance`) renew every calendar month (`month`, `resets_at`). New batches use pack credits first. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::OnDemandAPIApi.new

begin
  # Get On-Demand credit balance and model catalog
  result = api_instance.get_on_demand_credits
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->get_on_demand_credits: #{e}"
end
```

#### Using the get_on_demand_credits_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetOnDemandCredits200Response>, Integer, Hash)> get_on_demand_credits_with_http_info

```ruby
begin
  # Get On-Demand credit balance and model catalog
  data, status_code, headers = api_instance.get_on_demand_credits_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetOnDemandCredits200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->get_on_demand_credits_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**GetOnDemandCredits200Response**](GetOnDemandCredits200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_on_demand_batches

> <ListOnDemandBatches200Response> list_on_demand_batches(opts)

List On-Demand batches

Lists the account's On-Demand API batches newest first, with status, progress counts, reserved/charged/refunded credits, and timestamps. Supports `output=flat` and `output=csv`. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::OnDemandAPIApi.new
opts = {
  status: 'queued', # String | Filter by batch status.
  project_id: 56, # Integer | Filter batches linked to this project ID.
  page: 56, # Integer | 
  per_page: 56, # Integer | Max 100 (default 20).
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List On-Demand batches
  result = api_instance.list_on_demand_batches(opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->list_on_demand_batches: #{e}"
end
```

#### Using the list_on_demand_batches_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListOnDemandBatches200Response>, Integer, Hash)> list_on_demand_batches_with_http_info(opts)

```ruby
begin
  # List On-Demand batches
  data, status_code, headers = api_instance.list_on_demand_batches_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListOnDemandBatches200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling OnDemandAPIApi->list_on_demand_batches_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | Filter by batch status. | [optional] |
| **project_id** | **Integer** | Filter batches linked to this project ID. | [optional] |
| **page** | **Integer** |  | [optional] |
| **per_page** | **Integer** | Max 100 (default 20). | [optional] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**ListOnDemandBatches200Response**](ListOnDemandBatches200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


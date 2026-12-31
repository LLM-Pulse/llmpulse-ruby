# LLMPulse::AIAgentTrafficApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_agent_traffic_export**](AIAgentTrafficApi.md#create_agent_traffic_export) | **POST** /agent_traffic/exports | Create an Agent Analytics bulk export (Scale plan or above) |
| [**create_url_segmentation**](AIAgentTrafficApi.md#create_url_segmentation) | **POST** /url_segmentations | Create a Shared URL Segmentation (Scale plan or above) |
| [**delete_url_segmentation**](AIAgentTrafficApi.md#delete_url_segmentation) | **DELETE** /url_segmentations/{id} | Delete a Shared URL Segmentation (Scale plan or above) |
| [**get_agent_traffic**](AIAgentTrafficApi.md#get_agent_traffic) | **GET** /metrics/agent_traffic | AI bot crawler traffic (Scale plan or above) |
| [**get_agent_traffic_diagnostics**](AIAgentTrafficApi.md#get_agent_traffic_diagnostics) | **GET** /agent_traffic/diagnostics | Agent crawl diagnostics &amp; waste audit (Scale plan or above) |
| [**get_agent_traffic_export**](AIAgentTrafficApi.md#get_agent_traffic_export) | **GET** /agent_traffic/exports/{export_id} | Get an Agent Analytics export status &amp; download URL (Scale plan or above) |
| [**get_agent_traffic_referrals**](AIAgentTrafficApi.md#get_agent_traffic_referrals) | **GET** /agent_traffic/referrals | Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above) |
| [**get_agent_traffic_segments**](AIAgentTrafficApi.md#get_agent_traffic_segments) | **GET** /agent_traffic/segments | Segmented AI bot &amp; crawler traffic (Scale plan or above) |
| [**get_ai_traffic**](AIAgentTrafficApi.md#get_ai_traffic) | **GET** /metrics/ai_traffic | AI referral traffic (Scale plan or above) |
| [**get_web_analytics_schema**](AIAgentTrafficApi.md#get_web_analytics_schema) | **GET** /web_analytics/schema | Web analytics query format (Growth+) |
| [**list_agent_bots**](AIAgentTrafficApi.md#list_agent_bots) | **GET** /dimensions/agent_bots | AI bot catalog (Scale plan or above) |
| [**list_agent_traffic_urls**](AIAgentTrafficApi.md#list_agent_traffic_urls) | **GET** /agent_traffic/urls | Per-URL AI bot &amp; crawler traffic (Scale plan or above) |
| [**list_url_segmentations**](AIAgentTrafficApi.md#list_url_segmentations) | **GET** /url_segmentations | List Shared URL Segmentations (Scale plan or above) |
| [**preview_url_segmentation**](AIAgentTrafficApi.md#preview_url_segmentation) | **POST** /url_segmentations/preview | Preview Shared URL Segmentation rules (Scale plan or above) |
| [**query_web_analytics**](AIAgentTrafficApi.md#query_web_analytics) | **POST** /web_analytics/query | Live web analytics query (Growth+) |
| [**update_url_segmentation**](AIAgentTrafficApi.md#update_url_segmentation) | **PATCH** /url_segmentations/{id} | Update a Shared URL Segmentation (Scale plan or above) |


## create_agent_traffic_export

> <AgentTrafficExportResponse> create_agent_traffic_export(agent_traffic_export_create_request)

Create an Agent Analytics bulk export (Scale plan or above)

Creates an Agent Analytics bulk export in EU R2 storage (csv.gz, csv, or Enterprise-only parquet) across 6 datasets (per_url, bots_summary, segments_breakdown, crawl_x_logs, diagnostics_waste, referrals_ratio). Scale exports up to 14 days and Googlebot + OAI-SearchBot in csv.gz/csv; Scale+ through Partner++ export up to 30 days plus ChatGPT-User, PerplexityBot and Claude-SearchBot; Enterprise unlocks all 47 bots, 180 days, parquet, and crawl_x_logs. Requires a read_write API key and the Scale plan or above.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
agent_traffic_export_create_request = LLMPulse::AgentTrafficExportCreateRequest.new({project_id: 37}) # AgentTrafficExportCreateRequest | 

begin
  # Create an Agent Analytics bulk export (Scale plan or above)
  result = api_instance.create_agent_traffic_export(agent_traffic_export_create_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->create_agent_traffic_export: #{e}"
end
```

#### Using the create_agent_traffic_export_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AgentTrafficExportResponse>, Integer, Hash)> create_agent_traffic_export_with_http_info(agent_traffic_export_create_request)

```ruby
begin
  # Create an Agent Analytics bulk export (Scale plan or above)
  data, status_code, headers = api_instance.create_agent_traffic_export_with_http_info(agent_traffic_export_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AgentTrafficExportResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->create_agent_traffic_export_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **agent_traffic_export_create_request** | [**AgentTrafficExportCreateRequest**](AgentTrafficExportCreateRequest.md) |  |  |

### Return type

[**AgentTrafficExportResponse**](AgentTrafficExportResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_url_segmentation

> <UrlSegmentationMutationResponse> create_url_segmentation(url_segmentation_create_request)

Create a Shared URL Segmentation (Scale plan or above)

Creates a Shared URL Segmentation dimension for a project from either structured rules or Segment Language DSL (dsl_source). Scale supports 1 dimension with up to 20 rules; Scale+ through Partner++ support up to 3 dimensions with 30 rules each; Enterprise supports up to 10 dimensions with 50 rules each. Exceeding the dimension cap returns 422 ERR_LIMIT_REACHED. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
url_segmentation_create_request = LLMPulse::UrlSegmentationCreateRequest.new({project_id: 37, name: 'name_example'}) # UrlSegmentationCreateRequest | 

begin
  # Create a Shared URL Segmentation (Scale plan or above)
  result = api_instance.create_url_segmentation(url_segmentation_create_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->create_url_segmentation: #{e}"
end
```

#### Using the create_url_segmentation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UrlSegmentationMutationResponse>, Integer, Hash)> create_url_segmentation_with_http_info(url_segmentation_create_request)

```ruby
begin
  # Create a Shared URL Segmentation (Scale plan or above)
  data, status_code, headers = api_instance.create_url_segmentation_with_http_info(url_segmentation_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UrlSegmentationMutationResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->create_url_segmentation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url_segmentation_create_request** | [**UrlSegmentationCreateRequest**](UrlSegmentationCreateRequest.md) |  |  |

### Return type

[**UrlSegmentationMutationResponse**](UrlSegmentationMutationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_url_segmentation

> <UrlSegmentationDeleteResponse> delete_url_segmentation(project_id, id)

Delete a Shared URL Segmentation (Scale plan or above)

Deletes a Shared URL Segmentation dimension and its rules irreversibly. Underlying bot logs are not affected. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID
id = 56 # Integer | Dimension ID

begin
  # Delete a Shared URL Segmentation (Scale plan or above)
  result = api_instance.delete_url_segmentation(project_id, id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->delete_url_segmentation: #{e}"
end
```

#### Using the delete_url_segmentation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UrlSegmentationDeleteResponse>, Integer, Hash)> delete_url_segmentation_with_http_info(project_id, id)

```ruby
begin
  # Delete a Shared URL Segmentation (Scale plan or above)
  data, status_code, headers = api_instance.delete_url_segmentation_with_http_info(project_id, id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UrlSegmentationDeleteResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->delete_url_segmentation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **id** | **Integer** | Dimension ID |  |

### Return type

[**UrlSegmentationDeleteResponse**](UrlSegmentationDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_agent_traffic

> <AgentTrafficResponse> get_agent_traffic(project_id, opts)

AI bot crawler traffic (Scale plan or above)

Aggregated AI bot and search crawler traffic hitting the project's origin server (Googlebot, OAI-SearchBot, GPTBot, PerplexityBot, ClaudeBot, Google-Extended, etc.). Sourced from Cloudflare, Bunny CDN, log drains, S3/CloudFront, EU R2 Dropzone, or log uploads. Requires the Scale plan or above; lower tiers receive ERR_PLAN_REQUIRED. Scale returns Googlebot and OAI-SearchBot over the last 14 days; Scale+ through Partner++ unlock 30 days plus ChatGPT-User, PerplexityBot and Claude-SearchBot; Enterprise unlocks all 47 bots and up to 180 days. A range below 1, or a window whose from is later than its to, returns ERR_INVALID_PARAM.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | 
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  bot: 'bot_example', # String | Filter by bot slug (e.g. gptbot, claudebot, perplexitybot)
  company: 'company_example', # String | Filter by company (e.g. openai, anthropic, google)
  group_by: 'bot', # String | 
  granularity: 'day' # String | 
}

begin
  # AI bot crawler traffic (Scale plan or above)
  result = api_instance.get_agent_traffic(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic: #{e}"
end
```

#### Using the get_agent_traffic_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AgentTrafficResponse>, Integer, Hash)> get_agent_traffic_with_http_info(project_id, opts)

```ruby
begin
  # AI bot crawler traffic (Scale plan or above)
  data, status_code, headers = api_instance.get_agent_traffic_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AgentTrafficResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **Time** |  | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **bot** | **String** | Filter by bot slug (e.g. gptbot, claudebot, perplexitybot) | [optional] |
| **company** | **String** | Filter by company (e.g. openai, anthropic, google) | [optional] |
| **group_by** | **String** |  | [optional][default to &#39;bot&#39;] |
| **granularity** | **String** |  | [optional] |

### Return type

[**AgentTrafficResponse**](AgentTrafficResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_agent_traffic_diagnostics

> <AgentTrafficDiagnosticsResponse> get_agent_traffic_diagnostics(project_id, opts)

Agent crawl diagnostics & waste audit (Scale plan or above)

Crawl health diagnostics for AI bots and search crawlers: waste scorecard (2xx/3xx/4xx/5xx), exact HTTP status codes, bot verification breakdown (RFC 9421, IP CIDR, edge, unverified), TTFB latency histogram, content-type buckets, cache statuses, HTTP methods, and slowest URLs. Requires the Scale plan or above and a connected or imported agent traffic source.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | 
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  bot: 'bot_example', # String | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot).
  bot_category: 'ai_crawler', # String | Filter by bot intent category.
  host: 'host_example', # String | Filter by exact host.
  dimension: 'dimension_example', # String | Optional Shared URL segmentation dimension slug.
  segment: 'segment_example', # String | Optional segment slug filter within the dimension.
  verified_only: true, # Boolean | Only include requests verified as authentic crawlers.
  granularity: 'day' # String | 
}

begin
  # Agent crawl diagnostics & waste audit (Scale plan or above)
  result = api_instance.get_agent_traffic_diagnostics(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic_diagnostics: #{e}"
end
```

#### Using the get_agent_traffic_diagnostics_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AgentTrafficDiagnosticsResponse>, Integer, Hash)> get_agent_traffic_diagnostics_with_http_info(project_id, opts)

```ruby
begin
  # Agent crawl diagnostics & waste audit (Scale plan or above)
  data, status_code, headers = api_instance.get_agent_traffic_diagnostics_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AgentTrafficDiagnosticsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic_diagnostics_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **Time** |  | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **bot** | **String** | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot). | [optional] |
| **bot_category** | **String** | Filter by bot intent category. | [optional] |
| **host** | **String** | Filter by exact host. | [optional] |
| **dimension** | **String** | Optional Shared URL segmentation dimension slug. | [optional] |
| **segment** | **String** | Optional segment slug filter within the dimension. | [optional] |
| **verified_only** | **Boolean** | Only include requests verified as authentic crawlers. | [optional][default to false] |
| **granularity** | **String** |  | [optional] |

### Return type

[**AgentTrafficDiagnosticsResponse**](AgentTrafficDiagnosticsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_agent_traffic_export

> <AgentTrafficExportResponse> get_agent_traffic_export(project_id, export_id)

Get an Agent Analytics export status & download URL (Scale plan or above)

Returns the status, row count, file size, expiry, and a fresh presigned download URL for a completed Agent Analytics export. Requires the Scale plan or above.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID
export_id = 'export_id_example' # String | Export public_id (e.g. aae_...).

begin
  # Get an Agent Analytics export status & download URL (Scale plan or above)
  result = api_instance.get_agent_traffic_export(project_id, export_id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic_export: #{e}"
end
```

#### Using the get_agent_traffic_export_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AgentTrafficExportResponse>, Integer, Hash)> get_agent_traffic_export_with_http_info(project_id, export_id)

```ruby
begin
  # Get an Agent Analytics export status & download URL (Scale plan or above)
  data, status_code, headers = api_instance.get_agent_traffic_export_with_http_info(project_id, export_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AgentTrafficExportResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic_export_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **export_id** | **String** | Export public_id (e.g. aae_...). |  |

### Return type

[**AgentTrafficExportResponse**](AgentTrafficExportResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_agent_traffic_referrals

> <AgentTrafficReferralsResponse> get_agent_traffic_referrals(project_id, opts)

Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above)

Compares AI bot crawl volume against human referral visits by operator (OpenAI, Anthropic, Perplexity, Google, Bing), combining server-log human referrers and connected GA4 AI referral sessions. Supports output=flat and output=csv. Requires the Scale plan or above and a connected or imported agent traffic source.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | 
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  dimension: 'dimension_example', # String | Optional Shared URL segmentation dimension slug.
  segment: 'segment_example', # String | Optional segment slug filter within the dimension.
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above)
  result = api_instance.get_agent_traffic_referrals(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic_referrals: #{e}"
end
```

#### Using the get_agent_traffic_referrals_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AgentTrafficReferralsResponse>, Integer, Hash)> get_agent_traffic_referrals_with_http_info(project_id, opts)

```ruby
begin
  # Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above)
  data, status_code, headers = api_instance.get_agent_traffic_referrals_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AgentTrafficReferralsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic_referrals_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **Time** |  | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **dimension** | **String** | Optional Shared URL segmentation dimension slug. | [optional] |
| **segment** | **String** | Optional segment slug filter within the dimension. | [optional] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**AgentTrafficReferralsResponse**](AgentTrafficReferralsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_agent_traffic_segments

> <AgentTrafficSegmentsResponse> get_agent_traffic_segments(project_id, opts)

Segmented AI bot & crawler traffic (Scale plan or above)

Aggregated AI bot and search crawler traffic grouped by a project's Shared URL Segmentation dimension. Returns requests, unique URL count, 4xx/5xx errors, bytes, average TTFB, and traffic/URL shares per segment (including __other__). When the project has no shared dimension configured, dimension is null and data is empty. Supports output=flat and output=csv. Requires the Scale plan or above and a connected or imported agent traffic source.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | 
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  dimension: 'dimension_example', # String | Shared URL segmentation dimension slug (defaults to the project's primary shared dimension).
  bot: 'bot_example', # String | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot).
  company: 'company_example', # String | Filter by bot company (e.g. openai, anthropic, google, perplexity).
  host: 'host_example', # String | Filter by exact host.
  path: 'path_example', # String | Filter by URL path (substring match by default; exact match when path_match=exact).
  path_match: 'contains', # String | How to match the path filter.
  status: '2xx', # String | Filter to URLs with hits in a specific HTTP status class.
  verified_only: true, # Boolean | Restrict to requests verified as authentic crawlers.
  active_pages_only: true, # Boolean | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic).
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Segmented AI bot & crawler traffic (Scale plan or above)
  result = api_instance.get_agent_traffic_segments(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic_segments: #{e}"
end
```

#### Using the get_agent_traffic_segments_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AgentTrafficSegmentsResponse>, Integer, Hash)> get_agent_traffic_segments_with_http_info(project_id, opts)

```ruby
begin
  # Segmented AI bot & crawler traffic (Scale plan or above)
  data, status_code, headers = api_instance.get_agent_traffic_segments_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AgentTrafficSegmentsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_agent_traffic_segments_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **Time** |  | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **dimension** | **String** | Shared URL segmentation dimension slug (defaults to the project&#39;s primary shared dimension). | [optional] |
| **bot** | **String** | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). | [optional] |
| **company** | **String** | Filter by bot company (e.g. openai, anthropic, google, perplexity). | [optional] |
| **host** | **String** | Filter by exact host. | [optional] |
| **path** | **String** | Filter by URL path (substring match by default; exact match when path_match&#x3D;exact). | [optional] |
| **path_match** | **String** | How to match the path filter. | [optional][default to &#39;contains&#39;] |
| **status** | **String** | Filter to URLs with hits in a specific HTTP status class. | [optional] |
| **verified_only** | **Boolean** | Restrict to requests verified as authentic crawlers. | [optional][default to false] |
| **active_pages_only** | **Boolean** | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). | [optional][default to false] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**AgentTrafficSegmentsResponse**](AgentTrafficSegmentsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_ai_traffic

> <AiTrafficResponse> get_ai_traffic(project_id, opts)

AI referral traffic (Scale plan or above)

AI referral traffic for a project: human visits arriving from AI assistants (ChatGPT, Perplexity, Gemini, Claude, etc.), measured from the connected web analytics provider (Google Analytics 4, Adobe Analytics, PostHog, Plausible, Matomo or Piano). Sessions with a paid medium (such as cpc) are left out on Google Analytics 4 and Piano, the providers that report one. Returns per-source users, sessions and conversions with totals and a conversion rate. Requires a connected provider and the Scale plan; otherwise returns ERR_AI_TRAFFIC_NOT_CONNECTED or ERR_PLAN_REQUIRED. A range below 1, or a window whose from is later than its to, returns ERR_INVALID_PARAM.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | 
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  source: 'source_example', # String | Filter by a single AI source slug (e.g. chatgpt, perplexity, gemini, claude)
  granularity: 'day' # String | 
}

begin
  # AI referral traffic (Scale plan or above)
  result = api_instance.get_ai_traffic(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_ai_traffic: #{e}"
end
```

#### Using the get_ai_traffic_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AiTrafficResponse>, Integer, Hash)> get_ai_traffic_with_http_info(project_id, opts)

```ruby
begin
  # AI referral traffic (Scale plan or above)
  data, status_code, headers = api_instance.get_ai_traffic_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AiTrafficResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_ai_traffic_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **Time** |  | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **source** | **String** | Filter by a single AI source slug (e.g. chatgpt, perplexity, gemini, claude) | [optional] |
| **granularity** | **String** |  | [optional] |

### Return type

[**AiTrafficResponse**](AiTrafficResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_web_analytics_schema

> <WebAnalyticsSchemaResponse> get_web_analytics_schema(project_id)

Web analytics query format (Growth+)

How to query the web analytics provider connected to the project, live: the provider, the property every query runs on, the native query format it accepts, the allowed top-level fields, the rules the bridge enforces (the connected property is always used, only reads run, row limits), a worked example and, where the provider offers it, its live field list. Cached for an hour. Supported providers: Google Analytics 4, Adobe Analytics or Customer Journey Analytics, Matomo, PostHog, Plausible and Piano, connected on the AI Traffic page. Requires the Growth plan or above; otherwise ERR_PLAN_REQUIRED. Without a connected provider returns ERR_WEB_ANALYTICS_NOT_CONNECTED (404); a provider that refuses the stored credentials returns ERR_WEB_ANALYTICS_ACCESS_REVOKED (403); an unavailable provider, an exhausted provider quota, more than 20 uncached queries a minute or too many running at once for the project returns ERR_WEB_ANALYTICS_UPSTREAM (503): wait for the number of seconds in Retry-After before retrying.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID

begin
  # Web analytics query format (Growth+)
  result = api_instance.get_web_analytics_schema(project_id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_web_analytics_schema: #{e}"
end
```

#### Using the get_web_analytics_schema_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebAnalyticsSchemaResponse>, Integer, Hash)> get_web_analytics_schema_with_http_info(project_id)

```ruby
begin
  # Web analytics query format (Growth+)
  data, status_code, headers = api_instance.get_web_analytics_schema_with_http_info(project_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebAnalyticsSchemaResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->get_web_analytics_schema_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |

### Return type

[**WebAnalyticsSchemaResponse**](WebAnalyticsSchemaResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_agent_bots

> <AgentBotsResponse> list_agent_bots(project_id, opts)

AI bot catalog (Scale plan or above)

Static catalog of AI bots and search crawlers that Agent Analytics identifies. Useful for rendering filter UIs that mirror our internal classification (slug, display name, company, category, Cloudflare verified-bot mapping, description). Requires the Scale plan or above; lower tiers receive ERR_PLAN_REQUIRED. The equivalent MCP tool list_agent_bots is available on the Scale plan or above.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Accepted for compatibility and ignored. The catalog is the same for every project, so any value returns the same list and the project is not checked.
opts = {
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # AI bot catalog (Scale plan or above)
  result = api_instance.list_agent_bots(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->list_agent_bots: #{e}"
end
```

#### Using the list_agent_bots_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AgentBotsResponse>, Integer, Hash)> list_agent_bots_with_http_info(project_id, opts)

```ruby
begin
  # AI bot catalog (Scale plan or above)
  data, status_code, headers = api_instance.list_agent_bots_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AgentBotsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->list_agent_bots_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Accepted for compatibility and ignored. The catalog is the same for every project, so any value returns the same list and the project is not checked. |  |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**AgentBotsResponse**](AgentBotsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_agent_traffic_urls

> <AgentTrafficUrlsResponse> list_agent_traffic_urls(project_id, opts)

Per-URL AI bot & crawler traffic (Scale plan or above)

Paginated per-URL AI bot and search crawler traffic hitting the project's origin server. Returns requests, HTTP status breakdown (2xx/3xx/4xx/5xx and errors), bytes, average TTFB, verified request count, active-page flag, per-bot counts, and matched URL segment. Filter by bot, company, host, path, HTTP status class, URL segmentation dimension/segment, verified crawlers, or active pages; view aggregated (per host+path) or by_day (per day+host+path). Supports output=flat and output=csv. Requires the Scale plan or above (Scale: Googlebot and OAI-SearchBot over the last 14 days; Scale+ through Partner++: 30 days plus ChatGPT-User, PerplexityBot and Claude-SearchBot; Enterprise: all 47 bots over up to 180 days). Projects with no connected or imported agent traffic source receive ERR_AGENT_TRAFFIC_NOT_CONNECTED (404).

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | 
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  view: 'aggregated', # String | Grouping granularity for rows (aggregated per host+path, or by_day per day+host+path).
  bot: 'bot_example', # String | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot).
  company: 'company_example', # String | Filter by bot company (e.g. openai, anthropic, google, perplexity).
  host: 'host_example', # String | Filter by exact host (e.g. www.example.com).
  path: 'path_example', # String | Filter by URL path (substring match by default; exact match when path_match=exact).
  path_match: 'contains', # String | How to match the path filter.
  status: '2xx', # String | Filter to URLs with hits in a specific HTTP status class.
  dimension: 'dimension_example', # String | Shared URL segmentation dimension slug (defaults to the project's primary shared dimension; pass none to disable).
  segment: 'segment_example', # String | Filter to a single segment slug within the active dimension (including __other__).
  verified_only: true, # Boolean | Restrict to requests verified as authentic crawlers.
  active_pages_only: true, # Boolean | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic).
  sort: 'requests', # String | Sort field (default requests for aggregated, day for by_day; day is valid only when view=by_day).
  sort_dir: 'asc', # String | Sort direction.
  page: 56, # Integer | 
  per_page: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Per-URL AI bot & crawler traffic (Scale plan or above)
  result = api_instance.list_agent_traffic_urls(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->list_agent_traffic_urls: #{e}"
end
```

#### Using the list_agent_traffic_urls_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AgentTrafficUrlsResponse>, Integer, Hash)> list_agent_traffic_urls_with_http_info(project_id, opts)

```ruby
begin
  # Per-URL AI bot & crawler traffic (Scale plan or above)
  data, status_code, headers = api_instance.list_agent_traffic_urls_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AgentTrafficUrlsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->list_agent_traffic_urls_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **Time** |  | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **view** | **String** | Grouping granularity for rows (aggregated per host+path, or by_day per day+host+path). | [optional][default to &#39;aggregated&#39;] |
| **bot** | **String** | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). | [optional] |
| **company** | **String** | Filter by bot company (e.g. openai, anthropic, google, perplexity). | [optional] |
| **host** | **String** | Filter by exact host (e.g. www.example.com). | [optional] |
| **path** | **String** | Filter by URL path (substring match by default; exact match when path_match&#x3D;exact). | [optional] |
| **path_match** | **String** | How to match the path filter. | [optional][default to &#39;contains&#39;] |
| **status** | **String** | Filter to URLs with hits in a specific HTTP status class. | [optional] |
| **dimension** | **String** | Shared URL segmentation dimension slug (defaults to the project&#39;s primary shared dimension; pass none to disable). | [optional] |
| **segment** | **String** | Filter to a single segment slug within the active dimension (including __other__). | [optional] |
| **verified_only** | **Boolean** | Restrict to requests verified as authentic crawlers. | [optional][default to false] |
| **active_pages_only** | **Boolean** | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). | [optional][default to false] |
| **sort** | **String** | Sort field (default requests for aggregated, day for by_day; day is valid only when view&#x3D;by_day). | [optional] |
| **sort_dir** | **String** | Sort direction. | [optional][default to &#39;desc&#39;] |
| **page** | **Integer** |  | [optional][default to 1] |
| **per_page** | **Integer** |  | [optional][default to 20] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**AgentTrafficUrlsResponse**](AgentTrafficUrlsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_url_segmentations

> <UrlSegmentationsListResponse> list_url_segmentations(project_id, opts)

List Shared URL Segmentations (Scale plan or above)

Lists the Shared URL Segmentation dimensions configured for a project, with their structured rules, Segment Language DSL source, version, rule counts, and account dimension/rule limits. Supports output=flat and output=csv. Requires the Scale plan or above; team members need Project Settings read permission.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
project_id = 56 # Integer | Project ID
opts = {
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List Shared URL Segmentations (Scale plan or above)
  result = api_instance.list_url_segmentations(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->list_url_segmentations: #{e}"
end
```

#### Using the list_url_segmentations_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UrlSegmentationsListResponse>, Integer, Hash)> list_url_segmentations_with_http_info(project_id, opts)

```ruby
begin
  # List Shared URL Segmentations (Scale plan or above)
  data, status_code, headers = api_instance.list_url_segmentations_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UrlSegmentationsListResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->list_url_segmentations_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**UrlSegmentationsListResponse**](UrlSegmentationsListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## preview_url_segmentation

> <UrlSegmentationPreviewResponse> preview_url_segmentation(url_segmentation_preview_request)

Preview Shared URL Segmentation rules (Scale plan or above)

Evaluates candidate Shared URL Segmentation rules or Segment Language DSL (dsl_source) against real project URLs (up to 50,000 log URLs or owned cited URLs) without saving. Returns per-segment URL and request coverage, sample matched URLs, and top unmatched URLs. Pass suggest_unmatched=true to receive validated additive AI rule suggestions (new_rule or extend_rule) covering unmatched URLs while keeping existing rules intact (requires an active spendable account, Project Settings update permission for team members, and is unavailable on client portals). Suggestions use the monthly LLM Pulse Agent allowance of the account, and return ERR_QUOTA_EXCEEDED once it is used up. Read-only POST: works with read-only API keys. Requires the Scale plan or above and Project Settings read permission for team members.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
url_segmentation_preview_request = LLMPulse::UrlSegmentationPreviewRequest.new({project_id: 37}) # UrlSegmentationPreviewRequest | 

begin
  # Preview Shared URL Segmentation rules (Scale plan or above)
  result = api_instance.preview_url_segmentation(url_segmentation_preview_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->preview_url_segmentation: #{e}"
end
```

#### Using the preview_url_segmentation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UrlSegmentationPreviewResponse>, Integer, Hash)> preview_url_segmentation_with_http_info(url_segmentation_preview_request)

```ruby
begin
  # Preview Shared URL Segmentation rules (Scale plan or above)
  data, status_code, headers = api_instance.preview_url_segmentation_with_http_info(url_segmentation_preview_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UrlSegmentationPreviewResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->preview_url_segmentation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url_segmentation_preview_request** | [**UrlSegmentationPreviewRequest**](UrlSegmentationPreviewRequest.md) |  |  |

### Return type

[**UrlSegmentationPreviewResponse**](UrlSegmentationPreviewResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## query_web_analytics

> <WebAnalyticsQueryResponse> query_web_analytics(query_web_analytics_request)

Live web analytics query (Growth+)

Runs a read-only query, written in the connected provider's native format, against the project's property and returns columns and rows: a GA4 Data API runReport body, an Adobe Analytics or Customer Journey Analytics report request, Matomo Reporting API parameters (get methods only), PostHog HogQL, a Plausible Stats API v2 query or a Piano getData body. The connected property, site, report suite or project is always used and any property field in the query is ignored. Rows default to 100 and are capped at 5,000. Identical queries are answered from a 10-minute cache (cached: true). A query the provider rejects returns ERR_WEB_ANALYTICS_INVALID_QUERY (422) with the provider's own validation message. Each uncached query spends the customer's provider API quota. A read: no writable key is needed. Supported providers: Google Analytics 4, Adobe Analytics or Customer Journey Analytics, Matomo, PostHog, Plausible and Piano, connected on the AI Traffic page. Requires the Growth plan or above; otherwise ERR_PLAN_REQUIRED. Without a connected provider returns ERR_WEB_ANALYTICS_NOT_CONNECTED (404); a provider that refuses the stored credentials returns ERR_WEB_ANALYTICS_ACCESS_REVOKED (403); an unavailable provider, an exhausted provider quota, more than 20 uncached queries a minute or too many running at once for the project returns ERR_WEB_ANALYTICS_UPSTREAM (503): wait for the number of seconds in Retry-After before retrying.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
query_web_analytics_request = LLMPulse::QueryWebAnalyticsRequest.new({project_id: 37, query: 3.56}) # QueryWebAnalyticsRequest | 

begin
  # Live web analytics query (Growth+)
  result = api_instance.query_web_analytics(query_web_analytics_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->query_web_analytics: #{e}"
end
```

#### Using the query_web_analytics_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebAnalyticsQueryResponse>, Integer, Hash)> query_web_analytics_with_http_info(query_web_analytics_request)

```ruby
begin
  # Live web analytics query (Growth+)
  data, status_code, headers = api_instance.query_web_analytics_with_http_info(query_web_analytics_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebAnalyticsQueryResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->query_web_analytics_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **query_web_analytics_request** | [**QueryWebAnalyticsRequest**](QueryWebAnalyticsRequest.md) |  |  |

### Return type

[**WebAnalyticsQueryResponse**](WebAnalyticsQueryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_url_segmentation

> <UrlSegmentationMutationResponse> update_url_segmentation(id, url_segmentation_update_request)

Update a Shared URL Segmentation (Scale plan or above)

Updates a Shared URL Segmentation dimension's name, strip_www, other_label, and/or rules (or dsl_source). Changing the rules automatically increments the dimension version. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::AIAgentTrafficApi.new
id = 56 # Integer | Dimension ID
url_segmentation_update_request = LLMPulse::UrlSegmentationUpdateRequest.new({project_id: 37}) # UrlSegmentationUpdateRequest | 

begin
  # Update a Shared URL Segmentation (Scale plan or above)
  result = api_instance.update_url_segmentation(id, url_segmentation_update_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->update_url_segmentation: #{e}"
end
```

#### Using the update_url_segmentation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UrlSegmentationMutationResponse>, Integer, Hash)> update_url_segmentation_with_http_info(id, url_segmentation_update_request)

```ruby
begin
  # Update a Shared URL Segmentation (Scale plan or above)
  data, status_code, headers = api_instance.update_url_segmentation_with_http_info(id, url_segmentation_update_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UrlSegmentationMutationResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling AIAgentTrafficApi->update_url_segmentation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** | Dimension ID |  |
| **url_segmentation_update_request** | [**UrlSegmentationUpdateRequest**](UrlSegmentationUpdateRequest.md) |  |  |

### Return type

[**UrlSegmentationMutationResponse**](UrlSegmentationMutationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


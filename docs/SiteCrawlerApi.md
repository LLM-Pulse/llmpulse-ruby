# LLMPulse::SiteCrawlerApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**compare_site_crawls**](SiteCrawlerApi.md#compare_site_crawls) | **GET** /site_crawls/{id}/compare | Compare two Site Crawler runs |
| [**control_site_crawl**](SiteCrawlerApi.md#control_site_crawl) | **POST** /site_crawls/{id}/control | Control an active Site Crawler run |
| [**create_site_crawl_export**](SiteCrawlerApi.md#create_site_crawl_export) | **POST** /site_crawls/{id}/exports | Create a Site Crawler bulk export |
| [**create_site_crawl_extraction**](SiteCrawlerApi.md#create_site_crawl_extraction) | **POST** /site_crawl_extractions | Create a custom Site Crawler extraction |
| [**delete_site_crawl_extraction**](SiteCrawlerApi.md#delete_site_crawl_extraction) | **DELETE** /site_crawl_extractions/{id} | Delete a custom Site Crawler extraction |
| [**get_site_crawl**](SiteCrawlerApi.md#get_site_crawl) | **GET** /site_crawls/{id} | Get a Site Crawler run summary |
| [**get_site_crawl_export**](SiteCrawlerApi.md#get_site_crawl_export) | **GET** /site_crawls/{id}/exports/{export_id} | Get Site Crawler export status &amp; download URL |
| [**get_site_crawl_inlinks**](SiteCrawlerApi.md#get_site_crawl_inlinks) | **GET** /site_crawls/{id}/inlinks | List internal body inlinks for a URL |
| [**get_site_crawl_issues**](SiteCrawlerApi.md#get_site_crawl_issues) | **GET** /site_crawls/{id}/issues | List Site Crawler issues (5-state diff) |
| [**get_site_crawl_live_telemetry**](SiteCrawlerApi.md#get_site_crawl_live_telemetry) | **GET** /site_crawls/{id}/live | Get live Site Crawler telemetry |
| [**get_site_crawl_logs_join**](SiteCrawlerApi.md#get_site_crawl_logs_join) | **GET** /site_crawls/{id}/logs_join | Get Crawl x Logs cross-join report |
| [**get_site_crawl_page_content**](SiteCrawlerApi.md#get_site_crawl_page_content) | **GET** /site_crawls/{id}/page_content | Fetch archived page Markdown or HTML (+ optional diff) |
| [**get_site_crawl_segments**](SiteCrawlerApi.md#get_site_crawl_segments) | **GET** /site_crawls/{id}/segments | Get Site Crawler metrics by URL Segment |
| [**get_site_crawl_structure**](SiteCrawlerApi.md#get_site_crawl_structure) | **GET** /site_crawls/{id}/structure | Get Site Crawler structure report |
| [**inspect_site_crawl_url**](SiteCrawlerApi.md#inspect_site_crawl_url) | **GET** /site_crawls/{id}/url | Inspect a single crawled URL (360-degree dossier) |
| [**list_site_crawl_extractions**](SiteCrawlerApi.md#list_site_crawl_extractions) | **GET** /site_crawl_extractions | List custom Site Crawler extractions |
| [**list_site_crawls**](SiteCrawlerApi.md#list_site_crawls) | **GET** /site_crawls | List Site Crawler runs |
| [**query_site_crawl_urls**](SiteCrawlerApi.md#query_site_crawl_urls) | **POST** /site_crawls/{id}/urls/query | Query crawled URLs |
| [**run_site_crawl_extractions**](SiteCrawlerApi.md#run_site_crawl_extractions) | **POST** /site_crawls/{id}/extractions/run | Re-run custom extractions on 30-day HTML archive |
| [**start_site_crawl**](SiteCrawlerApi.md#start_site_crawl) | **POST** /site_crawls | Start a Site Crawler run |


## compare_site_crawls

> <CompareSiteCrawls200Response> compare_site_crawls(id, project_id, opts)

Compare two Site Crawler runs

Compares a crawl run against `base_run_id` (defaults to `previous`), returning executive deltas, robots.txt diff and sample URL transitions.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
project_id = 56 # Integer | Project ID
opts = {
  base_run_id: 'base_run_id_example', # String | 
  sample_limit: 56 # Integer | 
}

begin
  # Compare two Site Crawler runs
  result = api_instance.compare_site_crawls(id, project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->compare_site_crawls: #{e}"
end
```

#### Using the compare_site_crawls_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CompareSiteCrawls200Response>, Integer, Hash)> compare_site_crawls_with_http_info(id, project_id, opts)

```ruby
begin
  # Compare two Site Crawler runs
  data, status_code, headers = api_instance.compare_site_crawls_with_http_info(id, project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CompareSiteCrawls200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->compare_site_crawls_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |
| **base_run_id** | **String** |  | [optional][default to &#39;previous&#39;] |
| **sample_limit** | **Integer** |  | [optional][default to 25] |

### Return type

[**CompareSiteCrawls200Response**](CompareSiteCrawls200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## control_site_crawl

> <ControlSiteCrawl200Response> control_site_crawl(id, control_site_crawl_request)

Control an active Site Crawler run

Sends a live control command (`pause`, `resume`, `cancel`, or `speed`) to an active crawl run.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
control_site_crawl_request = LLMPulse::ControlSiteCrawlRequest.new({project_id: 37, action: 'pause'}) # ControlSiteCrawlRequest | 

begin
  # Control an active Site Crawler run
  result = api_instance.control_site_crawl(id, control_site_crawl_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->control_site_crawl: #{e}"
end
```

#### Using the control_site_crawl_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ControlSiteCrawl200Response>, Integer, Hash)> control_site_crawl_with_http_info(id, control_site_crawl_request)

```ruby
begin
  # Control an active Site Crawler run
  data, status_code, headers = api_instance.control_site_crawl_with_http_info(id, control_site_crawl_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ControlSiteCrawl200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->control_site_crawl_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **control_site_crawl_request** | [**ControlSiteCrawlRequest**](ControlSiteCrawlRequest.md) |  |  |

### Return type

[**ControlSiteCrawl200Response**](ControlSiteCrawl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_site_crawl_export

> <CreateSiteCrawlExport201Response> create_site_crawl_export(id, create_site_crawl_export_request)

Create a Site Crawler bulk export

Creates an async (or inline for small files) bulk export in Parquet or gzipped CSV format.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
create_site_crawl_export_request = LLMPulse::CreateSiteCrawlExportRequest.new({project_id: 37}) # CreateSiteCrawlExportRequest | 

begin
  # Create a Site Crawler bulk export
  result = api_instance.create_site_crawl_export(id, create_site_crawl_export_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->create_site_crawl_export: #{e}"
end
```

#### Using the create_site_crawl_export_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSiteCrawlExport201Response>, Integer, Hash)> create_site_crawl_export_with_http_info(id, create_site_crawl_export_request)

```ruby
begin
  # Create a Site Crawler bulk export
  data, status_code, headers = api_instance.create_site_crawl_export_with_http_info(id, create_site_crawl_export_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSiteCrawlExport201Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->create_site_crawl_export_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_site_crawl_export_request** | [**CreateSiteCrawlExportRequest**](CreateSiteCrawlExportRequest.md) |  |  |

### Return type

[**CreateSiteCrawlExport201Response**](CreateSiteCrawlExport201Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_site_crawl_extraction

> <CreateSiteCrawlExtraction201Response> create_site_crawl_extraction(create_site_crawl_extraction_request)

Create a custom Site Crawler extraction

Creates a project custom extraction rule (`css`, `regex`, or `jsonld`).

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
create_site_crawl_extraction_request = LLMPulse::CreateSiteCrawlExtractionRequest.new({project_id: 37, name: 'name_example', extractor_type: 'css', expression: 'expression_example'}) # CreateSiteCrawlExtractionRequest | 

begin
  # Create a custom Site Crawler extraction
  result = api_instance.create_site_crawl_extraction(create_site_crawl_extraction_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->create_site_crawl_extraction: #{e}"
end
```

#### Using the create_site_crawl_extraction_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSiteCrawlExtraction201Response>, Integer, Hash)> create_site_crawl_extraction_with_http_info(create_site_crawl_extraction_request)

```ruby
begin
  # Create a custom Site Crawler extraction
  data, status_code, headers = api_instance.create_site_crawl_extraction_with_http_info(create_site_crawl_extraction_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSiteCrawlExtraction201Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->create_site_crawl_extraction_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_site_crawl_extraction_request** | [**CreateSiteCrawlExtractionRequest**](CreateSiteCrawlExtractionRequest.md) |  |  |

### Return type

[**CreateSiteCrawlExtraction201Response**](CreateSiteCrawlExtraction201Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_site_crawl_extraction

> <DeleteSiteCrawlExtraction200Response> delete_site_crawl_extraction(id, project_id)

Delete a custom Site Crawler extraction

Permanently deletes a custom extraction rule belonging to the project.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 56 # Integer | 
project_id = 56 # Integer | Project ID

begin
  # Delete a custom Site Crawler extraction
  result = api_instance.delete_site_crawl_extraction(id, project_id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->delete_site_crawl_extraction: #{e}"
end
```

#### Using the delete_site_crawl_extraction_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteSiteCrawlExtraction200Response>, Integer, Hash)> delete_site_crawl_extraction_with_http_info(id, project_id)

```ruby
begin
  # Delete a custom Site Crawler extraction
  data, status_code, headers = api_instance.delete_site_crawl_extraction_with_http_info(id, project_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteSiteCrawlExtraction200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->delete_site_crawl_extraction_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **project_id** | **Integer** | Project ID |  |

### Return type

[**DeleteSiteCrawlExtraction200Response**](DeleteSiteCrawlExtraction200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_site_crawl

> <GetSiteCrawl200Response> get_site_crawl(id, project_id, opts)

Get a Site Crawler run summary

Returns the complete summary for one crawl run (or `latest`), including category Health Scores, robots.txt diff and optional overview distributions.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | Crawl run numeric ID or `latest`.
project_id = 56 # Integer | Project ID
opts = {
  include_overview: true, # Boolean | 
  logs_days: 56 # Integer | 
}

begin
  # Get a Site Crawler run summary
  result = api_instance.get_site_crawl(id, project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl: #{e}"
end
```

#### Using the get_site_crawl_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSiteCrawl200Response>, Integer, Hash)> get_site_crawl_with_http_info(id, project_id, opts)

```ruby
begin
  # Get a Site Crawler run summary
  data, status_code, headers = api_instance.get_site_crawl_with_http_info(id, project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSiteCrawl200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Crawl run numeric ID or &#x60;latest&#x60;. |  |
| **project_id** | **Integer** | Project ID |  |
| **include_overview** | **Boolean** |  | [optional][default to true] |
| **logs_days** | **Integer** |  | [optional][default to 30] |

### Return type

[**GetSiteCrawl200Response**](GetSiteCrawl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_site_crawl_export

> <CreateSiteCrawlExport201Response> get_site_crawl_export(id, export_id, project_id)

Get Site Crawler export status & download URL

Returns the current status, row count, file size and a fresh download URL for an export.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
export_id = 'export_id_example' # String | 
project_id = 56 # Integer | Project ID

begin
  # Get Site Crawler export status & download URL
  result = api_instance.get_site_crawl_export(id, export_id, project_id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_export: #{e}"
end
```

#### Using the get_site_crawl_export_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSiteCrawlExport201Response>, Integer, Hash)> get_site_crawl_export_with_http_info(id, export_id, project_id)

```ruby
begin
  # Get Site Crawler export status & download URL
  data, status_code, headers = api_instance.get_site_crawl_export_with_http_info(id, export_id, project_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSiteCrawlExport201Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_export_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **export_id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |

### Return type

[**CreateSiteCrawlExport201Response**](CreateSiteCrawlExport201Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_site_crawl_inlinks

> <GetSiteCrawlInlinks200Response> get_site_crawl_inlinks(id, project_id, opts)

List internal body inlinks for a URL

Lists internal body inlinks pointing to a target URL. Supports `output=flat` and `output=csv`.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
project_id = 56 # Integer | Project ID
opts = {
  url_id: 'url_id_example', # String | 
  path: 'path_example', # String | 
  limit: 56, # Integer | 
  offset: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List internal body inlinks for a URL
  result = api_instance.get_site_crawl_inlinks(id, project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_inlinks: #{e}"
end
```

#### Using the get_site_crawl_inlinks_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSiteCrawlInlinks200Response>, Integer, Hash)> get_site_crawl_inlinks_with_http_info(id, project_id, opts)

```ruby
begin
  # List internal body inlinks for a URL
  data, status_code, headers = api_instance.get_site_crawl_inlinks_with_http_info(id, project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSiteCrawlInlinks200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_inlinks_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |
| **url_id** | **String** |  | [optional] |
| **path** | **String** |  | [optional] |
| **limit** | **Integer** |  | [optional][default to 50] |
| **offset** | **Integer** |  | [optional][default to 0] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**GetSiteCrawlInlinks200Response**](GetSiteCrawlInlinks200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_site_crawl_issues

> <GetSiteCrawlIssues200Response> get_site_crawl_issues(id, project_id, opts)

List Site Crawler issues (5-state diff)

Lists issues detected in a crawl run with optional 5-state diff against `compare_run_id`. Supports `output=flat` and `output=csv`.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
project_id = 56 # Integer | Project ID
opts = {
  compare_run_id: 'compare_run_id_example', # String | 
  issue_code: 'issue_code_example', # String | 
  state: 'current', # String | 
  logs_days: 56, # Integer | 
  limit: 56, # Integer | 
  offset: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List Site Crawler issues (5-state diff)
  result = api_instance.get_site_crawl_issues(id, project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_issues: #{e}"
end
```

#### Using the get_site_crawl_issues_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSiteCrawlIssues200Response>, Integer, Hash)> get_site_crawl_issues_with_http_info(id, project_id, opts)

```ruby
begin
  # List Site Crawler issues (5-state diff)
  data, status_code, headers = api_instance.get_site_crawl_issues_with_http_info(id, project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSiteCrawlIssues200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_issues_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |
| **compare_run_id** | **String** |  | [optional] |
| **issue_code** | **String** |  | [optional] |
| **state** | **String** |  | [optional] |
| **logs_days** | **Integer** |  | [optional][default to 30] |
| **limit** | **Integer** |  | [optional][default to 50] |
| **offset** | **Integer** |  | [optional][default to 0] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**GetSiteCrawlIssues200Response**](GetSiteCrawlIssues200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_site_crawl_live_telemetry

> <GetSiteCrawlLiveTelemetry200Response> get_site_crawl_live_telemetry(id, project_id)

Get live Site Crawler telemetry

Returns a real-time telemetry snapshot for an active or recently finished crawl run.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
project_id = 56 # Integer | Project ID

begin
  # Get live Site Crawler telemetry
  result = api_instance.get_site_crawl_live_telemetry(id, project_id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_live_telemetry: #{e}"
end
```

#### Using the get_site_crawl_live_telemetry_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSiteCrawlLiveTelemetry200Response>, Integer, Hash)> get_site_crawl_live_telemetry_with_http_info(id, project_id)

```ruby
begin
  # Get live Site Crawler telemetry
  data, status_code, headers = api_instance.get_site_crawl_live_telemetry_with_http_info(id, project_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSiteCrawlLiveTelemetry200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_live_telemetry_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |

### Return type

[**GetSiteCrawlLiveTelemetry200Response**](GetSiteCrawlLiveTelemetry200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_site_crawl_logs_join

> <GetSiteCrawlLogsJoin200Response> get_site_crawl_logs_join(id, project_id, opts)

Get Crawl x Logs cross-join report

Cross-joins crawled pages with Agent Analytics server logs to measure bot coverage, crawl waste and orphan URLs.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
project_id = 56 # Integer | Project ID
opts = {
  logs_days: 56, # Integer | 
  sample_limit: 56 # Integer | 
}

begin
  # Get Crawl x Logs cross-join report
  result = api_instance.get_site_crawl_logs_join(id, project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_logs_join: #{e}"
end
```

#### Using the get_site_crawl_logs_join_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSiteCrawlLogsJoin200Response>, Integer, Hash)> get_site_crawl_logs_join_with_http_info(id, project_id, opts)

```ruby
begin
  # Get Crawl x Logs cross-join report
  data, status_code, headers = api_instance.get_site_crawl_logs_join_with_http_info(id, project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSiteCrawlLogsJoin200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_logs_join_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |
| **logs_days** | **Integer** |  | [optional][default to 30] |
| **sample_limit** | **Integer** |  | [optional][default to 25] |

### Return type

[**GetSiteCrawlLogsJoin200Response**](GetSiteCrawlLogsJoin200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_site_crawl_page_content

> <GetSiteCrawlPageContent200Response> get_site_crawl_page_content(id, project_id, opts)

Fetch archived page Markdown or HTML (+ optional diff)

Reads a single crawled page from the 30-day HTML archive (`source=raw` or `source=rendered`), returning clean Markdown (`content_format=markdown`) or HTML, plus an optional unified diff against `compare_run_id` (`diff_mode=previous_run`) or between raw HTTP and JavaScript-rendered HTML (`diff_mode=raw_vs_rendered`).

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
project_id = 56 # Integer | Project ID
opts = {
  url_id: 'url_id_example', # String | 
  path: 'path_example', # String | 
  content_format: 'markdown', # String | 
  source: 'raw', # String | 
  diff_mode: 'previous_run', # String | 
  max_chars: 56, # Integer | 
  compare_run_id: 'compare_run_id_example' # String | 
}

begin
  # Fetch archived page Markdown or HTML (+ optional diff)
  result = api_instance.get_site_crawl_page_content(id, project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_page_content: #{e}"
end
```

#### Using the get_site_crawl_page_content_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSiteCrawlPageContent200Response>, Integer, Hash)> get_site_crawl_page_content_with_http_info(id, project_id, opts)

```ruby
begin
  # Fetch archived page Markdown or HTML (+ optional diff)
  data, status_code, headers = api_instance.get_site_crawl_page_content_with_http_info(id, project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSiteCrawlPageContent200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_page_content_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |
| **url_id** | **String** |  | [optional] |
| **path** | **String** |  | [optional] |
| **content_format** | **String** |  | [optional][default to &#39;markdown&#39;] |
| **source** | **String** |  | [optional][default to &#39;raw&#39;] |
| **diff_mode** | **String** |  | [optional] |
| **max_chars** | **Integer** |  | [optional][default to 12000] |
| **compare_run_id** | **String** |  | [optional] |

### Return type

[**GetSiteCrawlPageContent200Response**](GetSiteCrawlPageContent200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_site_crawl_segments

> <GetSiteCrawlSegments200Response> get_site_crawl_segments(id, project_id, opts)

Get Site Crawler metrics by URL Segment

Evaluates a project's Shared URL Segmentation dimension against the crawl run. Supports `output=flat` and `output=csv`.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
project_id = 56 # Integer | Project ID
opts = {
  dimension_id: 56, # Integer | 
  logs_days: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Get Site Crawler metrics by URL Segment
  result = api_instance.get_site_crawl_segments(id, project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_segments: #{e}"
end
```

#### Using the get_site_crawl_segments_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSiteCrawlSegments200Response>, Integer, Hash)> get_site_crawl_segments_with_http_info(id, project_id, opts)

```ruby
begin
  # Get Site Crawler metrics by URL Segment
  data, status_code, headers = api_instance.get_site_crawl_segments_with_http_info(id, project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSiteCrawlSegments200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_segments_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |
| **dimension_id** | **Integer** |  | [optional] |
| **logs_days** | **Integer** |  | [optional][default to 30] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**GetSiteCrawlSegments200Response**](GetSiteCrawlSegments200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_site_crawl_structure

> <GetSiteCrawlStructure200Response> get_site_crawl_structure(id, project_id, opts)

Get Site Crawler structure report

Returns one structural diagnostics table selected via `section`. Supports `output=flat` and `output=csv`.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
project_id = 56 # Integer | Project ID
opts = {
  section: 'robots', # String | 
  compare_run_id: 'compare_run_id_example', # String | 
  logs_days: 56, # Integer | 
  limit: 56, # Integer | 
  offset: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Get Site Crawler structure report
  result = api_instance.get_site_crawl_structure(id, project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_structure: #{e}"
end
```

#### Using the get_site_crawl_structure_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSiteCrawlStructure200Response>, Integer, Hash)> get_site_crawl_structure_with_http_info(id, project_id, opts)

```ruby
begin
  # Get Site Crawler structure report
  data, status_code, headers = api_instance.get_site_crawl_structure_with_http_info(id, project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSiteCrawlStructure200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->get_site_crawl_structure_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |
| **section** | **String** |  | [optional][default to &#39;robots&#39;] |
| **compare_run_id** | **String** |  | [optional] |
| **logs_days** | **Integer** |  | [optional][default to 30] |
| **limit** | **Integer** |  | [optional][default to 50] |
| **offset** | **Integer** |  | [optional][default to 0] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**GetSiteCrawlStructure200Response**](GetSiteCrawlStructure200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## inspect_site_crawl_url

> <InspectSiteCrawlUrl200Response> inspect_site_crawl_url(id, project_id, opts)

Inspect a single crawled URL (360-degree dossier)

Returns the complete 360-degree diagnostic dossier for one URL identified by `url_id`, `url`, or `path`.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
project_id = 56 # Integer | Project ID
opts = {
  url_id: 'url_id_example', # String | 
  url: 'url_example', # String | 
  path: 'path_example', # String | 
  logs_days: 56 # Integer | 
}

begin
  # Inspect a single crawled URL (360-degree dossier)
  result = api_instance.inspect_site_crawl_url(id, project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->inspect_site_crawl_url: #{e}"
end
```

#### Using the inspect_site_crawl_url_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InspectSiteCrawlUrl200Response>, Integer, Hash)> inspect_site_crawl_url_with_http_info(id, project_id, opts)

```ruby
begin
  # Inspect a single crawled URL (360-degree dossier)
  data, status_code, headers = api_instance.inspect_site_crawl_url_with_http_info(id, project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InspectSiteCrawlUrl200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->inspect_site_crawl_url_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **project_id** | **Integer** | Project ID |  |
| **url_id** | **String** |  | [optional] |
| **url** | **String** |  | [optional] |
| **path** | **String** |  | [optional] |
| **logs_days** | **Integer** |  | [optional][default to 30] |

### Return type

[**InspectSiteCrawlUrl200Response**](InspectSiteCrawlUrl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_site_crawl_extractions

> <ListSiteCrawlExtractions200Response> list_site_crawl_extractions(project_id, opts)

List custom Site Crawler extractions

Lists custom extraction rules configured for the project. Supports `output=flat` and `output=csv`.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
project_id = 56 # Integer | Project ID
opts = {
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List custom Site Crawler extractions
  result = api_instance.list_site_crawl_extractions(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->list_site_crawl_extractions: #{e}"
end
```

#### Using the list_site_crawl_extractions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSiteCrawlExtractions200Response>, Integer, Hash)> list_site_crawl_extractions_with_http_info(project_id, opts)

```ruby
begin
  # List custom Site Crawler extractions
  data, status_code, headers = api_instance.list_site_crawl_extractions_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSiteCrawlExtractions200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->list_site_crawl_extractions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**ListSiteCrawlExtractions200Response**](ListSiteCrawlExtractions200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_site_crawls

> <ListSiteCrawls200Response> list_site_crawls(project_id, opts)

List Site Crawler runs

Lists Site Crawler runs for the specified project in reverse chronological order, along with non-secret crawler configuration and the account monthly URL crawl envelope. Supports `output=flat` and `output=csv`.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
project_id = 56 # Integer | Project ID
opts = {
  limit: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List Site Crawler runs
  result = api_instance.list_site_crawls(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->list_site_crawls: #{e}"
end
```

#### Using the list_site_crawls_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSiteCrawls200Response>, Integer, Hash)> list_site_crawls_with_http_info(project_id, opts)

```ruby
begin
  # List Site Crawler runs
  data, status_code, headers = api_instance.list_site_crawls_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSiteCrawls200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->list_site_crawls_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **limit** | **Integer** |  | [optional][default to 50] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**ListSiteCrawls200Response**](ListSiteCrawls200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## query_site_crawl_urls

> <QuerySiteCrawlUrls200Response> query_site_crawl_urls(id, query_site_crawl_urls_request, opts)

Query crawled URLs

Read-only POST endpoint that queries crawled URLs using structured AND/OR filters, presets, or natural-language queries. Supports `output=flat` and `output=csv`.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
query_site_crawl_urls_request = LLMPulse::QuerySiteCrawlUrlsRequest.new({project_id: 37}) # QuerySiteCrawlUrlsRequest | 
opts = {
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Query crawled URLs
  result = api_instance.query_site_crawl_urls(id, query_site_crawl_urls_request, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->query_site_crawl_urls: #{e}"
end
```

#### Using the query_site_crawl_urls_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<QuerySiteCrawlUrls200Response>, Integer, Hash)> query_site_crawl_urls_with_http_info(id, query_site_crawl_urls_request, opts)

```ruby
begin
  # Query crawled URLs
  data, status_code, headers = api_instance.query_site_crawl_urls_with_http_info(id, query_site_crawl_urls_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <QuerySiteCrawlUrls200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->query_site_crawl_urls_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **query_site_crawl_urls_request** | [**QuerySiteCrawlUrlsRequest**](QuerySiteCrawlUrlsRequest.md) |  |  |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**QuerySiteCrawlUrls200Response**](QuerySiteCrawlUrls200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## run_site_crawl_extractions

> <RunSiteCrawlExtractions200Response> run_site_crawl_extractions(id, run_site_crawl_extractions_request)

Re-run custom extractions on 30-day HTML archive

Scans archived raw or JavaScript-rendered HTML snapshots (`source=raw|rendered`) for the crawl run and regenerates custom extraction results.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
id = 'id_example' # String | 
run_site_crawl_extractions_request = LLMPulse::RunSiteCrawlExtractionsRequest.new({project_id: 37}) # RunSiteCrawlExtractionsRequest | 

begin
  # Re-run custom extractions on 30-day HTML archive
  result = api_instance.run_site_crawl_extractions(id, run_site_crawl_extractions_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->run_site_crawl_extractions: #{e}"
end
```

#### Using the run_site_crawl_extractions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RunSiteCrawlExtractions200Response>, Integer, Hash)> run_site_crawl_extractions_with_http_info(id, run_site_crawl_extractions_request)

```ruby
begin
  # Re-run custom extractions on 30-day HTML archive
  data, status_code, headers = api_instance.run_site_crawl_extractions_with_http_info(id, run_site_crawl_extractions_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RunSiteCrawlExtractions200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->run_site_crawl_extractions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **run_site_crawl_extractions_request** | [**RunSiteCrawlExtractionsRequest**](RunSiteCrawlExtractionsRequest.md) |  |  |

### Return type

[**RunSiteCrawlExtractions200Response**](RunSiteCrawlExtractions200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## start_site_crawl

> <StartSiteCrawl200Response> start_site_crawl(start_site_crawl_request)

Start a Site Crawler run

Starts a new Site Crawler run for the project in `standard`, `list`, or `sitemap_only` mode with optional JavaScript rendering (`render_mode`: `off`, `smart`, or `full`). Pass `dry_run: true` to validate monthly crawl envelope usage and RPS caps without starting a crawl.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::SiteCrawlerApi.new
start_site_crawl_request = LLMPulse::StartSiteCrawlRequest.new({project_id: 37}) # StartSiteCrawlRequest | 

begin
  # Start a Site Crawler run
  result = api_instance.start_site_crawl(start_site_crawl_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->start_site_crawl: #{e}"
end
```

#### Using the start_site_crawl_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StartSiteCrawl200Response>, Integer, Hash)> start_site_crawl_with_http_info(start_site_crawl_request)

```ruby
begin
  # Start a Site Crawler run
  data, status_code, headers = api_instance.start_site_crawl_with_http_info(start_site_crawl_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StartSiteCrawl200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling SiteCrawlerApi->start_site_crawl_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **start_site_crawl_request** | [**StartSiteCrawlRequest**](StartSiteCrawlRequest.md) |  |  |

### Return type

[**StartSiteCrawl200Response**](StartSiteCrawl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


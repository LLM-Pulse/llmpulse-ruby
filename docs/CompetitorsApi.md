# LLMPulse::CompetitorsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_competitor**](CompetitorsApi.md#create_competitor) | **POST** /competitors | Add a competitor |
| [**delete_competitor**](CompetitorsApi.md#delete_competitor) | **DELETE** /competitors/{id} | Delete a competitor |
| [**get_competitor_details**](CompetitorsApi.md#get_competitor_details) | **GET** /dimensions/competitors/{id} | Competitor details |
| [**list_competitor_content**](CompetitorsApi.md#list_competitor_content) | **GET** /competitors/content | List newly published competitor pages |
| [**list_competitor_suggestions**](CompetitorsApi.md#list_competitor_suggestions) | **GET** /competitors/suggestions | List competitor suggestions |
| [**list_competitors**](CompetitorsApi.md#list_competitors) | **GET** /dimensions/competitors | List competitors |
| [**update_competitor**](CompetitorsApi.md#update_competitor) | **PATCH** /competitors/{id} | Update a competitor |


## create_competitor

> <CompetitorCreateResponse> create_competitor(create_competitor_request)

Add a competitor

Adds a competitor with its own citation URL matching rule. Honours the per-plan max competitors cap. A `domain` rule on the project's own domain, or one of its subdomains, or a `host` rule on the project's own host, returns ERR_INVALID_PARAM; a `path_prefix` rule on it is accepted. Requires a `read_write` scope API key.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::CompetitorsApi.new
create_competitor_request = LLMPulse::CreateCompetitorRequest.new({project_id: 37, brand_name: 'brand_name_example', domain: 'domain_example'}) # CreateCompetitorRequest | 

begin
  # Add a competitor
  result = api_instance.create_competitor(create_competitor_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->create_competitor: #{e}"
end
```

#### Using the create_competitor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CompetitorCreateResponse>, Integer, Hash)> create_competitor_with_http_info(create_competitor_request)

```ruby
begin
  # Add a competitor
  data, status_code, headers = api_instance.create_competitor_with_http_info(create_competitor_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CompetitorCreateResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->create_competitor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_competitor_request** | [**CreateCompetitorRequest**](CreateCompetitorRequest.md) |  |  |

### Return type

[**CompetitorCreateResponse**](CompetitorCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_competitor

> <CompetitorDeleteResponse> delete_competitor(project_id, id)

Delete a competitor

Deletes a competitor (irreversible). It disappears immediately and frees a competitor slot; a background job then deletes its mentions, citations, sentiment and share of voice history. Its ads, shopping products, local businesses and brand entities are kept and move to the project or another competitor they match, or stay unattributed. Requires a `read_write` scope API key.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::CompetitorsApi.new
project_id = 56 # Integer | Project ID
id = 56 # Integer | 

begin
  # Delete a competitor
  result = api_instance.delete_competitor(project_id, id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->delete_competitor: #{e}"
end
```

#### Using the delete_competitor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CompetitorDeleteResponse>, Integer, Hash)> delete_competitor_with_http_info(project_id, id)

```ruby
begin
  # Delete a competitor
  data, status_code, headers = api_instance.delete_competitor_with_http_info(project_id, id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CompetitorDeleteResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->delete_competitor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **id** | **Integer** |  |  |

### Return type

[**CompetitorDeleteResponse**](CompetitorDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_competitor_details

> <CompetitorDetails> get_competitor_details(project_id, id)

Competitor details

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::CompetitorsApi.new
project_id = 56 # Integer | Project ID
id = 56 # Integer | 

begin
  # Competitor details
  result = api_instance.get_competitor_details(project_id, id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->get_competitor_details: #{e}"
end
```

#### Using the get_competitor_details_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CompetitorDetails>, Integer, Hash)> get_competitor_details_with_http_info(project_id, id)

```ruby
begin
  # Competitor details
  data, status_code, headers = api_instance.get_competitor_details_with_http_info(project_id, id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CompetitorDetails>
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->get_competitor_details_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **id** | **Integer** |  |  |

### Return type

[**CompetitorDetails**](CompetitorDetails.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_competitor_content

> <CompetitorContentResponse> list_competitor_content(project_id, opts)

List newly published competitor pages

Lists newly published pages detected on tracked competitor domains, newest first, along with whether this project's AI answers already cite each page (`cited`, `citations_count`), summary KPIs, and monitoring status per competitor. History is retained for 90 days. Available on all plans (MCP via OAuth works on every plan; REST API keys require Scale or above, or a grant), on white-label portals, and requires Agent Readiness read permission for team members. When two tracked competitors share the same canonical site, unfiltered pages attribute to the first competitor alphabetically (pass `competitor_id` to filter to a specific competitor).

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::CompetitorsApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 90. Default 30.
  from: Date.parse('2013-10-20'), # Date | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today.
  to: Date.parse('2013-10-20'), # Date | End date (YYYY-MM-DD), inclusive. Defaults to today.
  competitor_id: 56, # Integer | Filter newly published pages to one tracked competitor id in the project.
  cited: true, # Boolean | When true, returns only newly published competitor pages already cited in this project's AI answers; when false, returns only uncited pages.
  page: 56, # Integer | 
  per_page: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List newly published competitor pages
  result = api_instance.list_competitor_content(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->list_competitor_content: #{e}"
end
```

#### Using the list_competitor_content_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CompetitorContentResponse>, Integer, Hash)> list_competitor_content_with_http_info(project_id, opts)

```ruby
begin
  # List newly published competitor pages
  data, status_code, headers = api_instance.list_competitor_content_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CompetitorContentResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->list_competitor_content_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 90. Default 30. | [optional] |
| **from** | **Date** | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] |
| **to** | **Date** | End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] |
| **competitor_id** | **Integer** | Filter newly published pages to one tracked competitor id in the project. | [optional] |
| **cited** | **Boolean** | When true, returns only newly published competitor pages already cited in this project&#39;s AI answers; when false, returns only uncited pages. | [optional] |
| **page** | **Integer** |  | [optional][default to 1] |
| **per_page** | **Integer** |  | [optional][default to 20] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**CompetitorContentResponse**](CompetitorContentResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_competitor_suggestions

> <CompetitorSuggestionsResponse> list_competitor_suggestions(project_id, opts)

List competitor suggestions

The two lists of the Suggested tab of the Competitors page. `basis=brands` (default) returns the competing brands the AI discovery proposed that are not tracked or rejected yet, with the names it would match and, when counted, how many answers name it (`mentions`). `basis=citations` returns the domains AI answers cite most that are not your own or tracked yet, with how many answers cite each (`citations`). `discovery` tells whether a discovery run is still loading. Read-only: it never starts a discovery run, which the page starts from its Discover button. Add a suggestion with POST /competitors.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::CompetitorsApi.new
project_id = 56 # Integer | Project ID
opts = {
  basis: 'brands', # String | 
  query: 'query_example', # String | Only suggestions whose brand name or domain contains this text
  page: 56, # Integer | 
  per_page: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List competitor suggestions
  result = api_instance.list_competitor_suggestions(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->list_competitor_suggestions: #{e}"
end
```

#### Using the list_competitor_suggestions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CompetitorSuggestionsResponse>, Integer, Hash)> list_competitor_suggestions_with_http_info(project_id, opts)

```ruby
begin
  # List competitor suggestions
  data, status_code, headers = api_instance.list_competitor_suggestions_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CompetitorSuggestionsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->list_competitor_suggestions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **basis** | **String** |  | [optional][default to &#39;brands&#39;] |
| **query** | **String** | Only suggestions whose brand name or domain contains this text | [optional] |
| **page** | **Integer** |  | [optional][default to 1] |
| **per_page** | **Integer** |  | [optional][default to 20] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**CompetitorSuggestionsResponse**](CompetitorSuggestionsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_competitors

> <ListCompetitors200Response> list_competitors(project_id, opts)

List competitors

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::CompetitorsApi.new
project_id = 56 # Integer | Project ID
opts = {
  include_project_brand: true, # Boolean | When true, prepends the project brand with actor_type=project and is_own=true
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List competitors
  result = api_instance.list_competitors(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->list_competitors: #{e}"
end
```

#### Using the list_competitors_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListCompetitors200Response>, Integer, Hash)> list_competitors_with_http_info(project_id, opts)

```ruby
begin
  # List competitors
  data, status_code, headers = api_instance.list_competitors_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListCompetitors200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->list_competitors_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **include_project_brand** | **Boolean** | When true, prepends the project brand with actor_type&#x3D;project and is_own&#x3D;true | [optional][default to false] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**ListCompetitors200Response**](ListCompetitors200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_competitor

> <CompetitorUpdateResponse> update_competitor(id, update_competitor_request)

Update a competitor

Updates brand_name, the competitor website domain or host, matching_names (full replacement list; the brand name is always included automatically), color and/or the citation URL matching rule. Website domain/host and citation-rule changes share one seven-day cooldown per competitor; other fields remain editable during the cooldown. Moving to a `domain` rule on the project's own domain, or a `host` rule on its own host, returns ERR_INVALID_PARAM. Name, website or citation-rule changes re-run historical matching in the background: the competitor shows processing=true for a few minutes and further edits are rejected meanwhile. Requires a `read_write` scope API key.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::CompetitorsApi.new
id = 56 # Integer | 
update_competitor_request = LLMPulse::UpdateCompetitorRequest.new({project_id: 37}) # UpdateCompetitorRequest | 

begin
  # Update a competitor
  result = api_instance.update_competitor(id, update_competitor_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->update_competitor: #{e}"
end
```

#### Using the update_competitor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CompetitorUpdateResponse>, Integer, Hash)> update_competitor_with_http_info(id, update_competitor_request)

```ruby
begin
  # Update a competitor
  data, status_code, headers = api_instance.update_competitor_with_http_info(id, update_competitor_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CompetitorUpdateResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling CompetitorsApi->update_competitor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **update_competitor_request** | [**UpdateCompetitorRequest**](UpdateCompetitorRequest.md) |  |  |

### Return type

[**CompetitorUpdateResponse**](CompetitorUpdateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


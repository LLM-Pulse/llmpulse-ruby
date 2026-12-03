# LLMPulse::LocationsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_location**](LocationsApi.md#create_location) | **POST** /locations | Create a location |
| [**delete_location**](LocationsApi.md#delete_location) | **DELETE** /locations/{id} | Delete a location |
| [**find_location**](LocationsApi.md#find_location) | **GET** /locations/lookup | Look up candidate locations |
| [**list_locations**](LocationsApi.md#list_locations) | **GET** /dimensions/locations | List locations |
| [**update_location**](LocationsApi.md#update_location) | **PATCH** /locations/{id} | Rename a location |


## create_location

> <LocationResponse> create_location(location_create_request)

Create a location

Saves a city as a tracking location in a project from either a city name query or explicit coordinates. kind is optional and only accepts city for now. When a query matches several ambiguous places, returns 422 ERR_LOCATION_AMBIGUOUS with the candidates list in error.meta.candidates. Coordinates, kind and country_code are fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::LocationsApi.new
location_create_request = LLMPulse::LocationCreateRequest.new({project_id: 37}) # LocationCreateRequest | 

begin
  # Create a location
  result = api_instance.create_location(location_create_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->create_location: #{e}"
end
```

#### Using the create_location_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocationResponse>, Integer, Hash)> create_location_with_http_info(location_create_request)

```ruby
begin
  # Create a location
  data, status_code, headers = api_instance.create_location_with_http_info(location_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocationResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->create_location_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **location_create_request** | [**LocationCreateRequest**](LocationCreateRequest.md) |  |  |

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_location

> <LocationDeleteResponse> delete_location(project_id, id, opts)

Delete a location

Discards a saved tracking location from a project. When tracked prompts still belong to the location, returns 409 ERR_LOCATION_IN_USE with error.meta.prompts_count unless delete_prompts=true is passed to delete those prompts first. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::LocationsApi.new
project_id = 56 # Integer | Project ID
id = 56 # Integer | Saved location ID
opts = {
  delete_prompts: true # Boolean | When true, also deletes tracked prompts attached to this location before discarding it
}

begin
  # Delete a location
  result = api_instance.delete_location(project_id, id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->delete_location: #{e}"
end
```

#### Using the delete_location_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocationDeleteResponse>, Integer, Hash)> delete_location_with_http_info(project_id, id, opts)

```ruby
begin
  # Delete a location
  data, status_code, headers = api_instance.delete_location_with_http_info(project_id, id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocationDeleteResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->delete_location_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **id** | **Integer** | Saved location ID |  |
| **delete_prompts** | **Boolean** | When true, also deletes tracked prompts attached to this location before discarding it | [optional][default to false] |

### Return type

[**LocationDeleteResponse**](LocationDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## find_location

> <LocationLookupResponse> find_location(project_id, query, opts)

Look up candidate locations

Searches for candidate cities matching a query string and returns up to six normalized candidates in the canonical location format without saving them. Pass an optional country_code to narrow matches to one supported country. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::LocationsApi.new
project_id = 56 # Integer | Project ID
query = 'query_example' # String | City name to search for (at least 2 characters)
opts = {
  country_code: 'country_code_example' # String | Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES)
}

begin
  # Look up candidate locations
  result = api_instance.find_location(project_id, query, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->find_location: #{e}"
end
```

#### Using the find_location_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocationLookupResponse>, Integer, Hash)> find_location_with_http_info(project_id, query, opts)

```ruby
begin
  # Look up candidate locations
  data, status_code, headers = api_instance.find_location_with_http_info(project_id, query, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocationLookupResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->find_location_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **query** | **String** | City name to search for (at least 2 characters) |  |
| **country_code** | **String** | Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES) | [optional] |

### Return type

[**LocationLookupResponse**](LocationLookupResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_locations

> <LocationsListResponse> list_locations(project_id, opts)

List locations

Lists the saved tracking locations for a project, optionally narrowed by country_code, together with each location's tracked prompt count. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::LocationsApi.new
project_id = 56 # Integer | Project ID
opts = {
  country_code: 'country_code_example', # String | One ISO country code or a comma-separated list (e.g. US,GB,DE)
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List locations
  result = api_instance.list_locations(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->list_locations: #{e}"
end
```

#### Using the list_locations_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocationsListResponse>, Integer, Hash)> list_locations_with_http_info(project_id, opts)

```ruby
begin
  # List locations
  data, status_code, headers = api_instance.list_locations_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocationsListResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->list_locations_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **country_code** | **String** | One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**LocationsListResponse**](LocationsListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_location

> <LocationResponse> update_location(id, location_update_request)

Rename a location

Renames a saved tracking location. Only label can be changed; coordinates, kind and country_code remain fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::LocationsApi.new
id = 56 # Integer | Saved location ID
location_update_request = LLMPulse::LocationUpdateRequest.new({project_id: 37, label: 'label_example'}) # LocationUpdateRequest | 

begin
  # Rename a location
  result = api_instance.update_location(id, location_update_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->update_location: #{e}"
end
```

#### Using the update_location_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocationResponse>, Integer, Hash)> update_location_with_http_info(id, location_update_request)

```ruby
begin
  # Rename a location
  data, status_code, headers = api_instance.update_location_with_http_info(id, location_update_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocationResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling LocationsApi->update_location_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** | Saved location ID |  |
| **location_update_request** | [**LocationUpdateRequest**](LocationUpdateRequest.md) |  |  |

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


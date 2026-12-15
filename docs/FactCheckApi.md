# LLMPulse::FactCheckApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_fact_check_finding**](FactCheckApi.md#get_fact_check_finding) | **GET** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above) |
| [**get_fact_check_summary**](FactCheckApi.md#get_fact_check_summary) | **GET** /fact_check/summary | Fact Check summary (Scale plan or above) |
| [**launch_fact_check**](FactCheckApi.md#launch_fact_check) | **POST** /fact_check/runs | Launch a Fact Check run (Scale plan or above) |
| [**list_fact_check_facts**](FactCheckApi.md#list_fact_check_facts) | **GET** /fact_check/facts | List Fact Check facts (Scale plan or above) |
| [**list_fact_check_findings**](FactCheckApi.md#list_fact_check_findings) | **GET** /fact_check/findings | List Fact Check findings (Scale plan or above) |
| [**list_fact_check_runs**](FactCheckApi.md#list_fact_check_runs) | **GET** /fact_check/runs | List Fact Check runs (Scale plan or above) |
| [**list_fact_check_sheets**](FactCheckApi.md#list_fact_check_sheets) | **GET** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above) |


## get_fact_check_finding

> <FactCheckFindingResponse> get_fact_check_finding(id, project_id)

Get a Fact Check finding (Scale plan or above)

One finding from GET /fact_check/findings: title (what AI answers say), truth, plain-text explanation (why it is wrong) with evidence quote and URL from the brand's site, the fact it contradicts, diff_status vs the previous completed run, answers in the run and share, answers per AI model, up to five example answers (claim, quote, prompt, model, app_url), and cited pages stating the error with ownership and recommended action (update_page, request_correction or publish_correction). An id the project does not show returns 404 ERR_NOT_FOUND. Requires the Scale plan or above.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::FactCheckApi.new
id = 56 # Integer | The finding id from GET /fact_check/findings
project_id = 56 # Integer | Project ID

begin
  # Get a Fact Check finding (Scale plan or above)
  result = api_instance.get_fact_check_finding(id, project_id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->get_fact_check_finding: #{e}"
end
```

#### Using the get_fact_check_finding_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FactCheckFindingResponse>, Integer, Hash)> get_fact_check_finding_with_http_info(id, project_id)

```ruby
begin
  # Get a Fact Check finding (Scale plan or above)
  data, status_code, headers = api_instance.get_fact_check_finding_with_http_info(id, project_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FactCheckFindingResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->get_fact_check_finding_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** | The finding id from GET /fact_check/findings |  |
| **project_id** | **Integer** | Project ID |  |

### Return type

[**FactCheckFindingResponse**](FactCheckFindingResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_fact_check_summary

> <FactCheckSummaryResponse> get_fact_check_summary(project_id, opts)

Fact Check summary (Scale plan or above)

Summary of the latest completed Fact Check run of a project (or a specific run via run_id, or the latest completed run for a custom fact sheet via fact_sheet_id): accuracy (percentage of checked AI answers holding no confirmed error, null until a run completes), answers_checked, answers_with_error, findings by status (confirmed, partly_true, not_error), pages_stating_errors, diff against the previous completed run of the same mode and fact sheet (new, persists, resolved, accuracy_delta), any currently executing in_flight_run, and the account monthly quota. model narrows accuracy and finding counts to one AI model. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::FactCheckApi.new
project_id = 56 # Integer | Project ID
opts = {
  run_id: 56, # Integer | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND.
  fact_sheet_id: 56, # Integer | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's runs, latest results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
  model: 'chatgpt' # String | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message.
}

begin
  # Fact Check summary (Scale plan or above)
  result = api_instance.get_fact_check_summary(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->get_fact_check_summary: #{e}"
end
```

#### Using the get_fact_check_summary_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FactCheckSummaryResponse>, Integer, Hash)> get_fact_check_summary_with_http_info(project_id, opts)

```ruby
begin
  # Fact Check summary (Scale plan or above)
  data, status_code, headers = api_instance.get_fact_check_summary_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FactCheckSummaryResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->get_fact_check_summary_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **run_id** | **Integer** | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **fact_sheet_id** | **Integer** | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s runs, latest results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **model** | **String** | Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [optional] |

### Return type

[**FactCheckSummaryResponse**](FactCheckSummaryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## launch_fact_check

> <FactCheckRunLaunchResponse> launch_fact_check(fact_check_run_launch_request)

Launch a Fact Check run (Scale plan or above)

Launches an on-demand real-time Fact Check run for a project, sampling up to 300 recent brand-mentioning AI answers from the last 30 days (prioritizing brand prompts). Choose mode website (default) to check against facts read from the brand's website, or mode fact_sheet with fact_sheet_id to check against a custom fact sheet. Spends 1 run from the account's monthly Fact Check run allowance (shared across all projects; failed runs do not count). Typically completes in 2 to 4 minutes; poll GET /fact_check/runs until status is completed. Requires a read and write API key and the Scale plan or above.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::FactCheckApi.new
fact_check_run_launch_request = LLMPulse::FactCheckRunLaunchRequest.new({project_id: 37}) # FactCheckRunLaunchRequest | 

begin
  # Launch a Fact Check run (Scale plan or above)
  result = api_instance.launch_fact_check(fact_check_run_launch_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->launch_fact_check: #{e}"
end
```

#### Using the launch_fact_check_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FactCheckRunLaunchResponse>, Integer, Hash)> launch_fact_check_with_http_info(fact_check_run_launch_request)

```ruby
begin
  # Launch a Fact Check run (Scale plan or above)
  data, status_code, headers = api_instance.launch_fact_check_with_http_info(fact_check_run_launch_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FactCheckRunLaunchResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->launch_fact_check_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **fact_check_run_launch_request** | [**FactCheckRunLaunchRequest**](FactCheckRunLaunchRequest.md) |  |  |

### Return type

[**FactCheckRunLaunchResponse**](FactCheckRunLaunchResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## list_fact_check_facts

> <FactCheckFactsResponse> list_fact_check_facts(project_id, opts)

List Fact Check facts (Scale plan or above)

The facts Fact Check checks AI answers against: statements about the brand read from its own website, or set by the brand's team (team true; origin customer_edit when reworded, with the site's wording in original_statement, manual when added by hand, customer_choice when the team picked a side), each with its topic, source_url and observed_on. status active facts are in use; conflict facts are what the site says against itself or against the team's fact, grouped by conflict_key, waiting for the team to pick the true one in the app; off facts were turned off by the team and are never used until turned back on. Omit status for all three. facts_status says whether the site is being read (building), was read (ready) or the last read failed, and facts_refreshed_at when it was last read; at most max_facts facts are active. fact_sheet_id lists one fact sheet's facts instead (GET /fact_check/sheets), each with its period when it has one; facts_status and facts_refreshed_at are null then. Requires the Scale plan or above.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::FactCheckApi.new
project_id = 56 # Integer | Project ID
opts = {
  fact_sheet_id: 56, # Integer | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's runs, latest results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
  status: 'active', # String | active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three.
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List Fact Check facts (Scale plan or above)
  result = api_instance.list_fact_check_facts(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->list_fact_check_facts: #{e}"
end
```

#### Using the list_fact_check_facts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FactCheckFactsResponse>, Integer, Hash)> list_fact_check_facts_with_http_info(project_id, opts)

```ruby
begin
  # List Fact Check facts (Scale plan or above)
  data, status_code, headers = api_instance.list_fact_check_facts_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FactCheckFactsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->list_fact_check_facts_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **fact_sheet_id** | **Integer** | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s runs, latest results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **status** | **String** | active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three. | [optional] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**FactCheckFactsResponse**](FactCheckFactsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_fact_check_findings

> <FactCheckFindingsResponse> list_fact_check_findings(project_id, opts)

List Fact Check findings (Scale plan or above)

Lists findings from the latest completed Fact Check run (or a specific run_id, or the latest completed run for fact_sheet_id), ranked most serious first (pricing, plans, policies), then most repeated. Each row includes title (what the AI answers say), truth (from the brand's facts), topic, severity, status, diff_status (new or persists vs the previous completed run), answers, share, last_seen_at, own_site (a page of the brand's own site states it), fact_id and app_url. Filter by status (confirmed default, partly_true, not_error) and model. A finding whose fact the brand's team turned off is omitted. Requires the Scale plan or above.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::FactCheckApi.new
project_id = 56 # Integer | Project ID
opts = {
  run_id: 56, # Integer | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND.
  fact_sheet_id: 56, # Integer | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's runs, latest results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
  status: 'confirmed', # String | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct.
  model: 'chatgpt', # String | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message.
  page: 56, # Integer | 
  per_page: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List Fact Check findings (Scale plan or above)
  result = api_instance.list_fact_check_findings(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->list_fact_check_findings: #{e}"
end
```

#### Using the list_fact_check_findings_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FactCheckFindingsResponse>, Integer, Hash)> list_fact_check_findings_with_http_info(project_id, opts)

```ruby
begin
  # List Fact Check findings (Scale plan or above)
  data, status_code, headers = api_instance.list_fact_check_findings_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FactCheckFindingsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->list_fact_check_findings_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **run_id** | **Integer** | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **fact_sheet_id** | **Integer** | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s runs, latest results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **status** | **String** | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. | [optional][default to &#39;confirmed&#39;] |
| **model** | **String** | Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [optional] |
| **page** | **Integer** |  | [optional][default to 1] |
| **per_page** | **Integer** |  | [optional][default to 20] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**FactCheckFindingsResponse**](FactCheckFindingsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_fact_check_runs

> <FactCheckRunsResponse> list_fact_check_runs(project_id, opts)

List Fact Check runs (Scale plan or above)

Lists on-demand Fact Check runs of a project, most recent first, together with the account's monthly Fact Check run quota (shared across all projects; omitted for project-scoped API keys). Each run samples up to 300 recent brand-mentioning AI answers (last 30 days) and checks them in real time against either the brand's website facts (mode website) or a custom fact sheet (mode fact_sheet). Failed runs and admin runs do not count against the monthly allowance. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::FactCheckApi.new
project_id = 56 # Integer | Project ID
opts = {
  mode: 'website', # String | Filter by launch mode (website or fact_sheet).
  status: 'pending', # String | Filter by run status.
  fact_sheet_id: 56, # Integer | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's runs, latest results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
  page: 56, # Integer | 
  per_page: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List Fact Check runs (Scale plan or above)
  result = api_instance.list_fact_check_runs(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->list_fact_check_runs: #{e}"
end
```

#### Using the list_fact_check_runs_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FactCheckRunsResponse>, Integer, Hash)> list_fact_check_runs_with_http_info(project_id, opts)

```ruby
begin
  # List Fact Check runs (Scale plan or above)
  data, status_code, headers = api_instance.list_fact_check_runs_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FactCheckRunsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->list_fact_check_runs_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **mode** | **String** | Filter by launch mode (website or fact_sheet). | [optional] |
| **status** | **String** | Filter by run status. | [optional] |
| **fact_sheet_id** | **Integer** | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s runs, latest results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **page** | **Integer** |  | [optional][default to 1] |
| **per_page** | **Integer** |  | [optional][default to 20] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**FactCheckRunsResponse**](FactCheckRunsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_fact_check_sheets

> <FactCheckSheetsResponse> list_fact_check_sheets(project_id, opts)

List Fact Check fact sheets (Scale plan or above)

Lists the project's custom fact sheets. A fact sheet holds the facts the brand's team set for one subject (results for a period, product launch, policy, pricing update), optionally scoped to one collection's prompts (null checks all brand-mentioning prompts). Each row counts its accepted facts, completed runs, answers checked in its latest run and confirmed errors in its latest run. Pass an id as fact_sheet_id to POST /fact_check/runs to launch a run with it, or to GET /fact_check/runs, /fact_check/summary, /fact_check/findings or /fact_check/facts to read its results. Requires the Scale plan or above.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::FactCheckApi.new
project_id = 56 # Integer | Project ID
opts = {
  status: 'draft', # String | draft, active or archived. Omit for all three.
  page: 56, # Integer | 
  per_page: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List Fact Check fact sheets (Scale plan or above)
  result = api_instance.list_fact_check_sheets(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->list_fact_check_sheets: #{e}"
end
```

#### Using the list_fact_check_sheets_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FactCheckSheetsResponse>, Integer, Hash)> list_fact_check_sheets_with_http_info(project_id, opts)

```ruby
begin
  # List Fact Check fact sheets (Scale plan or above)
  data, status_code, headers = api_instance.list_fact_check_sheets_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FactCheckSheetsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling FactCheckApi->list_fact_check_sheets_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **status** | **String** | draft, active or archived. Omit for all three. | [optional] |
| **page** | **Integer** |  | [optional][default to 1] |
| **per_page** | **Integer** |  | [optional][default to 20] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**FactCheckSheetsResponse**](FactCheckSheetsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


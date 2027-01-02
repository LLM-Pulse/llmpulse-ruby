# LLMPulse::MetricsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_location_metrics**](MetricsApi.md#get_location_metrics) | **GET** /metrics/locations | Per-location visibility metrics |
| [**get_prompt_summary**](MetricsApi.md#get_prompt_summary) | **GET** /metrics/prompt_summary | Per-prompt metrics summary |
| [**get_share_of_voice**](MetricsApi.md#get_share_of_voice) | **GET** /metrics/sov | Share of Voice |
| [**get_summary**](MetricsApi.md#get_summary) | **GET** /metrics/summary | Aggregated metrics summary |
| [**get_timeseries**](MetricsApi.md#get_timeseries) | **GET** /metrics/timeseries | Time-series metrics |
| [**get_top_sources**](MetricsApi.md#get_top_sources) | **GET** /metrics/top_sources | Top cited sources |


## get_location_metrics

> <LocationMetricsResponse> get_location_metrics(project_id, opts)

Per-location visibility metrics

Per-location AI visibility comparison for every saved tracking location in the project. Returns Mention Rate, country baseline (matching unlocated prompts in the same country restricted to models that answered the location) and delta in percentage points, AI Visibility Score, average mention position, local leader (brand or active competitor on non_brand prompts only), models asked, and per-model breakdown. Supports flat and CSV output.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::MetricsApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given.
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  model: 'chatgpt', # String | Filter by one AI model. It must be a model enabled for the API key's user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview.
  collection_id: '12,34', # String | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize.
  collection_ids: [37], # Array<Integer> | Tags (collections) to include at once, as a union: one ID or a comma-separated list, e.g. collection_ids=12,15 (collection_ids[]=12&collection_ids[]=15 is also accepted). Combines with collection_id. An ID outside the project returns 422 ERR_INVALID_PARAM.
  country_code: 'country_code_example', # String | One ISO country code or a comma-separated list (e.g. US,GB,DE)
  location_id: '812,none', # String | Filter by one or more saved location IDs (comma-separated) or \"none\" for prompts tracked for the whole country with no location. Omit to include all prompts.
  language_code: 'language_code_example', # String | One ISO language code or a comma-separated list (e.g. en,es,de)
  brand_kind: 'brand', # String | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default.
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Per-location visibility metrics
  result = api_instance.get_location_metrics(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_location_metrics: #{e}"
end
```

#### Using the get_location_metrics_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocationMetricsResponse>, Integer, Hash)> get_location_metrics_with_http_info(project_id, opts)

```ruby
begin
  # Per-location visibility metrics
  data, status_code, headers = api_instance.get_location_metrics_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocationMetricsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_location_metrics_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM. | [optional] |
| **from** | **Time** | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given. | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **model** | **String** | Filter by one AI model. It must be a model enabled for the API key&#39;s user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview. | [optional] |
| **collection_id** | **String** | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize. | [optional] |
| **collection_ids** | [**Array&lt;Integer&gt;**](Integer.md) | Tags (collections) to include at once, as a union: one ID or a comma-separated list, e.g. collection_ids&#x3D;12,15 (collection_ids[]&#x3D;12&amp;collection_ids[]&#x3D;15 is also accepted). Combines with collection_id. An ID outside the project returns 422 ERR_INVALID_PARAM. | [optional] |
| **country_code** | **String** | One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] |
| **location_id** | **String** | Filter by one or more saved location IDs (comma-separated) or \&quot;none\&quot; for prompts tracked for the whole country with no location. Omit to include all prompts. | [optional] |
| **language_code** | **String** | One ISO language code or a comma-separated list (e.g. en,es,de) | [optional] |
| **brand_kind** | **String** | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default. | [optional] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**LocationMetricsResponse**](LocationMetricsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_prompt_summary

> <PromptSummaryResponse> get_prompt_summary(project_id, opts)

Per-prompt metrics summary

Paginated per-prompt aggregated metrics. Returns responses, mentions, citations, mention_rate, citation_rate, avg_mention_position and avg_position per prompt, plus the brand sentiment of its responses (sentiment_responses, the five sentiment percentages and net_sentiment, computed like the sentiment timeseries; they need the Growth plan or above, and below it they are left out of every row and listed in `plan_required_fields`, which is always present and empty when nothing is left out) and the prompt's classification (country_code, language_code, prompt_type, brand_kind and tags, as in /dimensions/prompts). Citations and citation rate include visible citations and background source references; avg_position uses visible citations only. Pass `breakdown=model` to split each prompt by model.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::MetricsApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given.
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  breakdown: 'model', # String | Add per-(prompt, model) rows to the output
  model: 'chatgpt', # String | Filter by one AI model. It must be a model enabled for the API key's user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview.
  collection_id: '12,34', # String | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize.
  country_code: 'country_code_example', # String | One ISO country code or a comma-separated list (e.g. US,GB,DE)
  location_id: '812,none', # String | Filter by one or more saved location IDs (comma-separated) or \"none\" for prompts tracked for the whole country with no location. Omit to include all prompts.
  language_code: 'language_code_example', # String | One ISO language code or a comma-separated list (e.g. en,es,de)
  prompt: 56, # Integer | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM.
  prompt_type: 'prompt_type_example', # String | One prompt type or a comma-separated list: informational, navigational, commercial, transactional
  brand_kind: 'brand', # String | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default.
  sort: 'responses', # String | 
  sort_dir: 'asc', # String | 
  page: 56, # Integer | 
  per_page: 56, # Integer | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Per-prompt metrics summary
  result = api_instance.get_prompt_summary(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_prompt_summary: #{e}"
end
```

#### Using the get_prompt_summary_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PromptSummaryResponse>, Integer, Hash)> get_prompt_summary_with_http_info(project_id, opts)

```ruby
begin
  # Per-prompt metrics summary
  data, status_code, headers = api_instance.get_prompt_summary_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PromptSummaryResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_prompt_summary_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM. | [optional] |
| **from** | **Time** | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given. | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **breakdown** | **String** | Add per-(prompt, model) rows to the output | [optional] |
| **model** | **String** | Filter by one AI model. It must be a model enabled for the API key&#39;s user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview. | [optional] |
| **collection_id** | **String** | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize. | [optional] |
| **country_code** | **String** | One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] |
| **location_id** | **String** | Filter by one or more saved location IDs (comma-separated) or \&quot;none\&quot; for prompts tracked for the whole country with no location. Omit to include all prompts. | [optional] |
| **language_code** | **String** | One ISO language code or a comma-separated list (e.g. en,es,de) | [optional] |
| **prompt** | **Integer** | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM. | [optional] |
| **prompt_type** | **String** | One prompt type or a comma-separated list: informational, navigational, commercial, transactional | [optional] |
| **brand_kind** | **String** | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default. | [optional] |
| **sort** | **String** |  | [optional][default to &#39;responses&#39;] |
| **sort_dir** | **String** |  | [optional][default to &#39;desc&#39;] |
| **page** | **Integer** |  | [optional][default to 1] |
| **per_page** | **Integer** |  | [optional][default to 20] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**PromptSummaryResponse**](PromptSummaryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_share_of_voice

> <SovResponse> get_share_of_voice(project_id, opts)

Share of Voice

Share of Voice breakdown comparing your project to competitors. Returns over_time, current snapshot, and a Top-4 + Others breakdown.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::MetricsApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given.
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  granularity: 'day', # String | 
  competitors: 'competitors_example', # String | Comma-separated competitor IDs (a malformed or unknown ID returns ERR_INVALID_PARAM)
  model: 'chatgpt', # String | Filter by one AI model. It must be a model enabled for the API key's user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview.
  collection_id: '12,34', # String | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize.
  prompt: 56, # Integer | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM.
  prompt_type: 'prompt_type_example', # String | One prompt type or a comma-separated list: informational, navigational, commercial, transactional
  brand_kind: 'brand', # String | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default.
  output: 'flat', # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
  view: 'over_time', # String | Which Share of Voice projection to flatten. It applies only together with 'output'; an unknown value returns 422 ERR_INVALID_PARAM with or without it. 'over_time' (default) is one row per date and actor, 'current' the ranked snapshot, 'breakdown' the Top 4 plus Others.
  country_code: 'country_code_example', # String | One ISO country code or a comma-separated list (e.g. US,GB,DE)
  location_id: '812,none', # String | Filter by one or more saved location IDs (comma-separated) or \"none\" for prompts tracked for the whole country with no location. Omit to include all prompts.
  language_code: 'language_code_example', # String | One ISO language code or a comma-separated list (e.g. en,es,de)
  include_project: true # Boolean | 
}

begin
  # Share of Voice
  result = api_instance.get_share_of_voice(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_share_of_voice: #{e}"
end
```

#### Using the get_share_of_voice_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SovResponse>, Integer, Hash)> get_share_of_voice_with_http_info(project_id, opts)

```ruby
begin
  # Share of Voice
  data, status_code, headers = api_instance.get_share_of_voice_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SovResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_share_of_voice_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM. | [optional] |
| **from** | **Time** | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given. | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **granularity** | **String** |  | [optional] |
| **competitors** | **String** | Comma-separated competitor IDs (a malformed or unknown ID returns ERR_INVALID_PARAM) | [optional] |
| **model** | **String** | Filter by one AI model. It must be a model enabled for the API key&#39;s user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview. | [optional] |
| **collection_id** | **String** | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize. | [optional] |
| **prompt** | **Integer** | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM. | [optional] |
| **prompt_type** | **String** | One prompt type or a comma-separated list: informational, navigational, commercial, transactional | [optional] |
| **brand_kind** | **String** | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default. | [optional] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |
| **view** | **String** | Which Share of Voice projection to flatten. It applies only together with &#39;output&#39;; an unknown value returns 422 ERR_INVALID_PARAM with or without it. &#39;over_time&#39; (default) is one row per date and actor, &#39;current&#39; the ranked snapshot, &#39;breakdown&#39; the Top 4 plus Others. | [optional][default to &#39;over_time&#39;] |
| **country_code** | **String** | One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] |
| **location_id** | **String** | Filter by one or more saved location IDs (comma-separated) or \&quot;none\&quot; for prompts tracked for the whole country with no location. Omit to include all prompts. | [optional] |
| **language_code** | **String** | One ISO language code or a comma-separated list (e.g. en,es,de) | [optional] |
| **include_project** | **Boolean** |  | [optional][default to true] |

### Return type

[**SovResponse**](SovResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_summary

> <SummaryResponse> get_summary(project_id, opts)

Aggregated metrics summary

Same as /metrics/timeseries but adds a `summary` block with total/min/max/last per metric per actor, plus a `position_distribution` block (Position 1, Position 2, Position 3+). Citations and citation rate include visible citations and background source references. Background references use position 0 and are excluded from avg_position and position distributions. `total` is a SUM for count metrics (mentions, citations, responses). For rate/percentage and average metrics (visibility/mention_rate, citation_rate, sentiment shares, net_sentiment, avg_position, avg_mention_position) it pools the whole window, the number the app shows for the same filters; visibility is all mentions over all responses, never a mean of the period rates, which would weigh a period of 2 responses like one of 200. ai_visibility_score is the window's points over its tracking runs. Rates are never summed. Each summary row carries an `aggregation` field (`sum` or `average`).

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::MetricsApi.new
project_id = 56 # Integer | Project ID
opts = {
  metrics: 'metrics_example', # String | Comma-separated list of metrics: mentions, citations, responses, mention_rate, visibility (alias for mention_rate), weighted_visibility, ai_visibility_score (alias for weighted_visibility), citation_rate, avg_position, avg_mention_position, net_sentiment, sentiment_very_positive, sentiment_positive, sentiment_neutral, sentiment_negative, sentiment_very_negative. Citations and citation_rate include visible citations and background source references; avg_position uses visible citations only. weighted_visibility (ai_visibility_score) is position-weighted points divided by the tracking runs (days, weeks or months at the account's tracking frequency) with responses, per period and for the summary total. The sentiment metrics (net_sentiment and the five sentiment_* shares) need the Growth plan or above: below it a request that names one answers 403 ERR_PLAN_REQUIRED.
  granularity: 'day', # String | 
  range: 56, # Integer | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given.
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  competitors: 'competitors_example', # String | Comma-separated competitor IDs (a malformed or unknown ID returns ERR_INVALID_PARAM)
  model: 'chatgpt', # String | Filter by one AI model. It must be a model enabled for the API key's user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview.
  collection_id: '12,34', # String | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize.
  prompt: 56, # Integer | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM.
  prompt_type: 'prompt_type_example', # String | One prompt type or a comma-separated list: informational, navigational, commercial, transactional
  brand_kind: 'brand', # String | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default.
  output: 'flat', # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
  country_code: 'country_code_example', # String | One ISO country code or a comma-separated list (e.g. US,GB,DE)
  location_id: '812,none', # String | Filter by one or more saved location IDs (comma-separated) or \"none\" for prompts tracked for the whole country with no location. Omit to include all prompts.
  language_code: 'language_code_example', # String | One ISO language code or a comma-separated list (e.g. en,es,de)
  include_project: true # Boolean | 
}

begin
  # Aggregated metrics summary
  result = api_instance.get_summary(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_summary: #{e}"
end
```

#### Using the get_summary_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SummaryResponse>, Integer, Hash)> get_summary_with_http_info(project_id, opts)

```ruby
begin
  # Aggregated metrics summary
  data, status_code, headers = api_instance.get_summary_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SummaryResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_summary_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **metrics** | **String** | Comma-separated list of metrics: mentions, citations, responses, mention_rate, visibility (alias for mention_rate), weighted_visibility, ai_visibility_score (alias for weighted_visibility), citation_rate, avg_position, avg_mention_position, net_sentiment, sentiment_very_positive, sentiment_positive, sentiment_neutral, sentiment_negative, sentiment_very_negative. Citations and citation_rate include visible citations and background source references; avg_position uses visible citations only. weighted_visibility (ai_visibility_score) is position-weighted points divided by the tracking runs (days, weeks or months at the account&#39;s tracking frequency) with responses, per period and for the summary total. The sentiment metrics (net_sentiment and the five sentiment_* shares) need the Growth plan or above: below it a request that names one answers 403 ERR_PLAN_REQUIRED. | [optional] |
| **granularity** | **String** |  | [optional] |
| **range** | **Integer** | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM. | [optional] |
| **from** | **Time** | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given. | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **competitors** | **String** | Comma-separated competitor IDs (a malformed or unknown ID returns ERR_INVALID_PARAM) | [optional] |
| **model** | **String** | Filter by one AI model. It must be a model enabled for the API key&#39;s user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview. | [optional] |
| **collection_id** | **String** | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize. | [optional] |
| **prompt** | **Integer** | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM. | [optional] |
| **prompt_type** | **String** | One prompt type or a comma-separated list: informational, navigational, commercial, transactional | [optional] |
| **brand_kind** | **String** | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default. | [optional] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |
| **country_code** | **String** | One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] |
| **location_id** | **String** | Filter by one or more saved location IDs (comma-separated) or \&quot;none\&quot; for prompts tracked for the whole country with no location. Omit to include all prompts. | [optional] |
| **language_code** | **String** | One ISO language code or a comma-separated list (e.g. en,es,de) | [optional] |
| **include_project** | **Boolean** |  | [optional][default to true] |

### Return type

[**SummaryResponse**](SummaryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_timeseries

> <TimeseriesResponse> get_timeseries(project_id, opts)

Time-series metrics

Returns time-series data for one or more metrics, broken down by actor (project + competitors). Supports day/week/month granularity, with sticky carry-forward semantics for week/month aggregates.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::MetricsApi.new
project_id = 56 # Integer | Project ID
opts = {
  metrics: 'metrics_example', # String | Comma-separated list of metrics: mentions, citations, responses, mention_rate, visibility (alias for mention_rate), weighted_visibility, ai_visibility_score (alias for weighted_visibility), citation_rate, avg_position, avg_mention_position, net_sentiment, sentiment_very_positive, sentiment_positive, sentiment_neutral, sentiment_negative, sentiment_very_negative. Citations and citation_rate include visible citations and background source references; avg_position uses visible citations only. weighted_visibility (ai_visibility_score) is position-weighted points divided by the tracking runs (days, weeks or months at the account's tracking frequency) with responses, per period and for the summary total. The sentiment metrics (net_sentiment and the five sentiment_* shares) need the Growth plan or above: below it a request that names one answers 403 ERR_PLAN_REQUIRED.
  granularity: 'day', # String | 
  range: 56, # Integer | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given.
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  competitors: 'competitors_example', # String | Comma-separated competitor IDs (a malformed or unknown ID returns ERR_INVALID_PARAM)
  model: 'chatgpt', # String | Filter by one AI model. It must be a model enabled for the API key's user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview.
  collection_id: '12,34', # String | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize.
  country_code: 'country_code_example', # String | One ISO country code or a comma-separated list (e.g. US,GB,DE)
  location_id: '812,none', # String | Filter by one or more saved location IDs (comma-separated) or \"none\" for prompts tracked for the whole country with no location. Omit to include all prompts.
  language_code: 'language_code_example', # String | One ISO language code or a comma-separated list (e.g. en,es,de)
  prompt: 56, # Integer | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM.
  prompt_type: 'prompt_type_example', # String | One prompt type or a comma-separated list: informational, navigational, commercial, transactional
  brand_kind: 'brand', # String | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default.
  include_project: true, # Boolean | 
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # Time-series metrics
  result = api_instance.get_timeseries(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_timeseries: #{e}"
end
```

#### Using the get_timeseries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TimeseriesResponse>, Integer, Hash)> get_timeseries_with_http_info(project_id, opts)

```ruby
begin
  # Time-series metrics
  data, status_code, headers = api_instance.get_timeseries_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TimeseriesResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_timeseries_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **metrics** | **String** | Comma-separated list of metrics: mentions, citations, responses, mention_rate, visibility (alias for mention_rate), weighted_visibility, ai_visibility_score (alias for weighted_visibility), citation_rate, avg_position, avg_mention_position, net_sentiment, sentiment_very_positive, sentiment_positive, sentiment_neutral, sentiment_negative, sentiment_very_negative. Citations and citation_rate include visible citations and background source references; avg_position uses visible citations only. weighted_visibility (ai_visibility_score) is position-weighted points divided by the tracking runs (days, weeks or months at the account&#39;s tracking frequency) with responses, per period and for the summary total. The sentiment metrics (net_sentiment and the five sentiment_* shares) need the Growth plan or above: below it a request that names one answers 403 ERR_PLAN_REQUIRED. | [optional] |
| **granularity** | **String** |  | [optional] |
| **range** | **Integer** | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM. | [optional] |
| **from** | **Time** | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given. | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **competitors** | **String** | Comma-separated competitor IDs (a malformed or unknown ID returns ERR_INVALID_PARAM) | [optional] |
| **model** | **String** | Filter by one AI model. It must be a model enabled for the API key&#39;s user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview. | [optional] |
| **collection_id** | **String** | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize. | [optional] |
| **country_code** | **String** | One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] |
| **location_id** | **String** | Filter by one or more saved location IDs (comma-separated) or \&quot;none\&quot; for prompts tracked for the whole country with no location. Omit to include all prompts. | [optional] |
| **language_code** | **String** | One ISO language code or a comma-separated list (e.g. en,es,de) | [optional] |
| **prompt** | **Integer** | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM. | [optional] |
| **prompt_type** | **String** | One prompt type or a comma-separated list: informational, navigational, commercial, transactional | [optional] |
| **brand_kind** | **String** | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default. | [optional] |
| **include_project** | **Boolean** |  | [optional][default to true] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**TimeseriesResponse**](TimeseriesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_top_sources

> <TopSourcesResponse> get_top_sources(project_id, opts)

Top cited sources

Registrable domains most frequently cited in AI responses for the project, including visible inline citations (position >= 1) and background source references (position 0, consulted without a visible inline link) unless inline_only=true. Filter by source_type (owned, competitor, third_party, social_media, own_domain, ugc, background) and combine with inline_only=true to exclude background references. This endpoint remains a domain rollup when exact-subdomain matching is enabled. Results can be sorted by total responses, average mention rate, or average visibility.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::MetricsApi.new
project_id = 56 # Integer | Project ID
opts = {
  range: 56, # Integer | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM.
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given.
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
  model: 'chatgpt', # String | Filter by one AI model. It must be a model enabled for the API key's user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview.
  collection_id: '12,34', # String | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize.
  country_code: 'country_code_example', # String | One ISO country code or a comma-separated list (e.g. US,GB,DE)
  location_id: '812,none', # String | Filter by one or more saved location IDs (comma-separated) or \"none\" for prompts tracked for the whole country with no location. Omit to include all prompts.
  language_code: 'language_code_example', # String | One ISO language code or a comma-separated list (e.g. en,es,de)
  prompt: 56, # Integer | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM.
  prompt_type: 'prompt_type_example', # String | One prompt type or a comma-separated list: informational, navigational, commercial, transactional
  brand_kind: 'brand', # String | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default.
  sort: 'total_responses', # String | 
  query: 'query_example', # String | Filter domains by case-insensitive partial match
  source_type: 'owned', # String | Filter by source ownership or classification list (background keeps position-0 unlinked sources only).
  inline_only: true, # Boolean | When true, exclude background source references (position 0) and count visible inline citations (position >= 1) only.
  site_kind: 'site_kind_example', # String | Filter by domain site classification (one value or comma-separated list): editorial_publication, community_social, reference_database, organization_site, marketplace_directory, documentation, review_platform, search_portal, mixed, other, unknown (unknown also includes unclassified domains). Any other value returns 422 ERR_INVALID_PARAM.
  owner_type: 'owner_type_example', # String | Filter by domain owner type (one value or comma-separated list): company, government, academic_research, nonprofit_association, individual_community, unknown (unknown also includes unclassified domains). Any other value returns 422 ERR_INVALID_PARAM.
  page: 56, # Integer | 
  per_page: 56, # Integer | 
  output: 'flat', # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
  collection_ids: [37], # Array<Integer> | Tags (collections) to include at once, as a union: one ID or a comma-separated list, e.g. collection_ids=12,15 (collection_ids[]=12&collection_ids[]=15 is also accepted). Combines with collection_id. An ID outside the project returns 422 ERR_INVALID_PARAM.
  domains: ['inner_example'] # Array<String> | Restrict the result to these exact domains, case-insensitive: one domain or a comma-separated list, e.g. domains=wikipedia.org,reddit.com. The bracket form domains[]=wikipedia.org&domains[]=reddit.com is also accepted.
}

begin
  # Top cited sources
  result = api_instance.get_top_sources(project_id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_top_sources: #{e}"
end
```

#### Using the get_top_sources_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TopSourcesResponse>, Integer, Hash)> get_top_sources_with_http_info(project_id, opts)

```ruby
begin
  # Top cited sources
  data, status_code, headers = api_instance.get_top_sources_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TopSourcesResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling MetricsApi->get_top_sources_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |
| **range** | **Integer** | Number of days to look back, today included. Required unless from is given, and from/to win when both are given: a request with neither range nor from, or a range that is not a plain positive number (even beside from/to), returns 422 ERR_INVALID_PARAM. | [optional] |
| **from** | **Time** | Start of the window, instead of range (to then defaults to the end of today). Required unless range is given. | [optional] |
| **to** | **Time** | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **model** | **String** | Filter by one AI model. It must be a model enabled for the API key&#39;s user and switched on in the project: any other value returns 422 ERR_INVALID_PARAM with the valid values in the message. The legacy values google-ai-mode and google-ai-overview are also accepted, as ai_mode and ai_overview. | [optional] |
| **collection_id** | **String** | One collection/tag ID or a comma-separated list of IDs. A query value is always a string on the wire, so it is typed as one: the previous integer-or-string union made generators emit a wrapper type they could not serialize. | [optional] |
| **country_code** | **String** | One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] |
| **location_id** | **String** | Filter by one or more saved location IDs (comma-separated) or \&quot;none\&quot; for prompts tracked for the whole country with no location. Omit to include all prompts. | [optional] |
| **language_code** | **String** | One ISO language code or a comma-separated list (e.g. en,es,de) | [optional] |
| **prompt** | **Integer** | Filter by prompt ID. An id that is not a plain positive number, or that names no prompt of the project, returns 422 ERR_INVALID_PARAM. | [optional] |
| **prompt_type** | **String** | One prompt type or a comma-separated list: informational, navigational, commercial, transactional | [optional] |
| **brand_kind** | **String** | Filter by brand kind: brand (own brand/products), brand_other (competitors/other brands), non_brand (generic, no brand named). For fair 1:1 brand-vs-competitor comparisons (visibility, share of voice), use non_brand: brand-focused prompts skew results toward the brand they name. The in-app Overview page applies non_brand by default. | [optional] |
| **sort** | **String** |  | [optional][default to &#39;total_responses&#39;] |
| **query** | **String** | Filter domains by case-insensitive partial match | [optional] |
| **source_type** | **String** | Filter by source ownership or classification list (background keeps position-0 unlinked sources only). | [optional] |
| **inline_only** | **Boolean** | When true, exclude background source references (position 0) and count visible inline citations (position &gt;&#x3D; 1) only. | [optional][default to false] |
| **site_kind** | **String** | Filter by domain site classification (one value or comma-separated list): editorial_publication, community_social, reference_database, organization_site, marketplace_directory, documentation, review_platform, search_portal, mixed, other, unknown (unknown also includes unclassified domains). Any other value returns 422 ERR_INVALID_PARAM. | [optional] |
| **owner_type** | **String** | Filter by domain owner type (one value or comma-separated list): company, government, academic_research, nonprofit_association, individual_community, unknown (unknown also includes unclassified domains). Any other value returns 422 ERR_INVALID_PARAM. | [optional] |
| **page** | **Integer** |  | [optional][default to 1] |
| **per_page** | **Integer** |  | [optional][default to 20] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |
| **collection_ids** | [**Array&lt;Integer&gt;**](Integer.md) | Tags (collections) to include at once, as a union: one ID or a comma-separated list, e.g. collection_ids&#x3D;12,15 (collection_ids[]&#x3D;12&amp;collection_ids[]&#x3D;15 is also accepted). Combines with collection_id. An ID outside the project returns 422 ERR_INVALID_PARAM. | [optional] |
| **domains** | [**Array&lt;String&gt;**](String.md) | Restrict the result to these exact domains, case-insensitive: one domain or a comma-separated list, e.g. domains&#x3D;wikipedia.org,reddit.com. The bracket form domains[]&#x3D;wikipedia.org&amp;domains[]&#x3D;reddit.com is also accepted. | [optional] |

### Return type

[**TopSourcesResponse**](TopSourcesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


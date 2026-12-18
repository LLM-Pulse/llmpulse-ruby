# LLMPulse::ProjectsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_project**](ProjectsApi.md#create_project) | **POST** /projects | Create a project (fast mode) |
| [**create_project_draft**](ProjectsApi.md#create_project_draft) | **POST** /project_drafts | Start a project draft (wizard step 1) |
| [**delete_project**](ProjectsApi.md#delete_project) | **DELETE** /projects/{id} | Delete a project |
| [**finalize_project_draft**](ProjectsApi.md#finalize_project_draft) | **POST** /project_drafts/{id}/finalize | Finalize a draft into a real project |
| [**get_project_details**](ProjectsApi.md#get_project_details) | **GET** /dimensions/projects/{id} | Project details |
| [**get_project_draft**](ProjectsApi.md#get_project_draft) | **GET** /project_drafts/{id} | Read a project draft |
| [**list_locales**](ProjectsApi.md#list_locales) | **GET** /dimensions/locales | List locales with data |
| [**list_models**](ProjectsApi.md#list_models) | **GET** /dimensions/models | List models with data |
| [**list_projects**](ProjectsApi.md#list_projects) | **GET** /dimensions/projects | List projects |
| [**update_project**](ProjectsApi.md#update_project) | **PATCH** /projects/{id} | Update a project profile (Brand Book) |
| [**update_project_draft**](ProjectsApi.md#update_project_draft) | **PATCH** /project_drafts/{id} | Submit a wizard step |


## create_project

> <ProjectCreateResponse> create_project(project_create_request)

Create a project (fast mode)

Create a complete project in one call: project fields, prompts (queued for execution and categorization), collections tagging those prompts, competitors, weekly email subscription. With pitch true it creates a pitch project instead: a one-off snapshot for a prospect that runs once, takes no project slot and is deleted after 90 days (kept until deleted on a full white-label or embed account) unless converted; ERR_PLAN_REQUIRED when the account is below the Scale tier, on a trial or not an agency or platform account (error.meta.access says which), ERR_QUOTA_EXCEEDED when the month's pitch projects are used (error.meta.resets_on), ERR_INVALID_PARAM for more than 100 prompts or a domain the account tracks or pitched in the last 90 days. A prompt over 2,000 bytes returns ERR_INVALID_PARAM with error.meta.reason prompt_too_long before anything is created. Accounts billed per project type under a pricing agreement choose the project's type with project_type (such as core or lean; omitted, the account's default type), which sets its prompt cap and its price. The response lists same_domain_projects so an accidental duplicate is visible; it never blocks the create. Its prompts get their first answers within about 24 hours, as far as the account's allowance of AI answers for the cycle covers them; the rest run when the allowance resets. Idempotent via `external_identifier` (embed-enabled accounts only; replay returns 200 with the existing project). Requires a `read_write` scope API key.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
project_create_request = LLMPulse::ProjectCreateRequest.new({website_url: 'https://acme.com', name: 'Acme', main_country: 'US', main_language: 'en'}) # ProjectCreateRequest | 

begin
  # Create a project (fast mode)
  result = api_instance.create_project(project_create_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->create_project: #{e}"
end
```

#### Using the create_project_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ProjectCreateResponse>, Integer, Hash)> create_project_with_http_info(project_create_request)

```ruby
begin
  # Create a project (fast mode)
  data, status_code, headers = api_instance.create_project_with_http_info(project_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ProjectCreateResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->create_project_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_create_request** | [**ProjectCreateRequest**](ProjectCreateRequest.md) |  |  |

### Return type

[**ProjectCreateResponse**](ProjectCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_project_draft

> <ProjectDraftResponse> create_project_draft(create_project_draft_request)

Start a project draft (wizard step 1)

Start the multi-step project-creation wizard. Returns a draft_id plus AI suggestions (name, description, industry, brand aliases) for the URL. Cold URLs can take up to ~2 minutes to analyze; pass suggest=false to skip AI and respond instantly. Drafts expire after 24h. Requires a `read_write` scope API key.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
create_project_draft_request = LLMPulse::CreateProjectDraftRequest.new({website_url: 'website_url_example', main_country: 'main_country_example', main_language: 'main_language_example'}) # CreateProjectDraftRequest | 

begin
  # Start a project draft (wizard step 1)
  result = api_instance.create_project_draft(create_project_draft_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->create_project_draft: #{e}"
end
```

#### Using the create_project_draft_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ProjectDraftResponse>, Integer, Hash)> create_project_draft_with_http_info(create_project_draft_request)

```ruby
begin
  # Start a project draft (wizard step 1)
  data, status_code, headers = api_instance.create_project_draft_with_http_info(create_project_draft_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ProjectDraftResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->create_project_draft_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_project_draft_request** | [**CreateProjectDraftRequest**](CreateProjectDraftRequest.md) |  |  |

### Return type

[**ProjectDraftResponse**](ProjectDraftResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_project

> <ProjectDeleteResponse> delete_project(id)

Delete a project

Deletes a project, like Delete Project in Project Settings. The project disappears at once from the app, GET /dimensions/projects and every other endpoint, and frees a project slot. For 14 days it can be restored in the app (Account Settings > Deleted projects; there is no restore endpoint); after that a background job deletes its prompts, answers, mentions, citations, sentiment, competitors and metrics history for good. API keys limited to it stop reaching it at once and reach it again if it is restored; once it is deleted for good they lose it, and a key left with no project is revoked. A project that is already being deleted, or that the key cannot see, answers ERR_PROJECT_NOT_FOUND. Requires an account-wide `read_write` scope API key: a key limited to some projects answers ERR_KEY_PROJECT_SCOPED. A team member needs permission to delete projects.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
id = 56 # Integer | 

begin
  # Delete a project
  result = api_instance.delete_project(id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->delete_project: #{e}"
end
```

#### Using the delete_project_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ProjectDeleteResponse>, Integer, Hash)> delete_project_with_http_info(id)

```ruby
begin
  # Delete a project
  data, status_code, headers = api_instance.delete_project_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ProjectDeleteResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->delete_project_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |

### Return type

[**ProjectDeleteResponse**](ProjectDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## finalize_project_draft

> finalize_project_draft(id, opts)

Finalize a draft into a real project

Creates the project with all accumulated draft data (same effects as POST /projects). Idempotent: finalizing an already-finalized draft returns 200 with the existing project. Optional overrides: weekly_email_subscribed, execute_prompts_immediately.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
id = 'id_example' # String | 
opts = {
  finalize_project_draft_request: LLMPulse::FinalizeProjectDraftRequest.new # FinalizeProjectDraftRequest | 
}

begin
  # Finalize a draft into a real project
  api_instance.finalize_project_draft(id, opts)
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->finalize_project_draft: #{e}"
end
```

#### Using the finalize_project_draft_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> finalize_project_draft_with_http_info(id, opts)

```ruby
begin
  # Finalize a draft into a real project
  data, status_code, headers = api_instance.finalize_project_draft_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->finalize_project_draft_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **finalize_project_draft_request** | [**FinalizeProjectDraftRequest**](FinalizeProjectDraftRequest.md) |  | [optional] |

### Return type

nil (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_project_details

> <ProjectDetails> get_project_details(id)

Project details

Detailed info for one project: matching_names, additional_owned_domains, owned_platform_paths, industry, business model, primary products, target audience, brand voice, locale, app store IDs, prompt_limit (the project's own prompt cap, null without one), project_type (the pricing agreement type the project is billed as, such as core or lean, null without one), stats (incl. prompts_by_brand_kind counts and prompts_available, how many prompts can still be added: the lower of the project's free slots and the account's remaining prompts, null when neither caps it), data_coverage (models, countries and languages with data), the status of each data connection (search_console, ai_traffic, agent_traffic) with the connect_url where the user connects it, and for a pitch project its pitch_expires_at and pitch_run (when it ran, the AI models it asked and how many answers arrived).

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
id = 56 # Integer | 

begin
  # Project details
  result = api_instance.get_project_details(id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->get_project_details: #{e}"
end
```

#### Using the get_project_details_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ProjectDetails>, Integer, Hash)> get_project_details_with_http_info(id)

```ruby
begin
  # Project details
  data, status_code, headers = api_instance.get_project_details_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ProjectDetails>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->get_project_details_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |

### Return type

[**ProjectDetails**](ProjectDetails.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_project_draft

> <ProjectDraftResponse> get_project_draft(id, opts)

Read a project draft

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
id = 'id_example' # String | Draft id (draft_...)
opts = {
  include_suggestions: true # Boolean | Cache-only: returns suggestions for the current step if already generated, never triggers AI
}

begin
  # Read a project draft
  result = api_instance.get_project_draft(id, opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->get_project_draft: #{e}"
end
```

#### Using the get_project_draft_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ProjectDraftResponse>, Integer, Hash)> get_project_draft_with_http_info(id, opts)

```ruby
begin
  # Read a project draft
  data, status_code, headers = api_instance.get_project_draft_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ProjectDraftResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->get_project_draft_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Draft id (draft_...) |  |
| **include_suggestions** | **Boolean** | Cache-only: returns suggestions for the current step if already generated, never triggers AI | [optional][default to false] |

### Return type

[**ProjectDraftResponse**](ProjectDraftResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_locales

> <LocalesResponse> list_locales(project_id)

List locales with data

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
project_id = 56 # Integer | Project ID

begin
  # List locales with data
  result = api_instance.list_locales(project_id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->list_locales: #{e}"
end
```

#### Using the list_locales_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocalesResponse>, Integer, Hash)> list_locales_with_http_info(project_id)

```ruby
begin
  # List locales with data
  data, status_code, headers = api_instance.list_locales_with_http_info(project_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocalesResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->list_locales_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |

### Return type

[**LocalesResponse**](LocalesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_models

> <ModelsResponse> list_models(project_id)

List models with data

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
project_id = 56 # Integer | Project ID

begin
  # List models with data
  result = api_instance.list_models(project_id)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->list_models: #{e}"
end
```

#### Using the list_models_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ModelsResponse>, Integer, Hash)> list_models_with_http_info(project_id)

```ruby
begin
  # List models with data
  data, status_code, headers = api_instance.list_models_with_http_info(project_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ModelsResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->list_models_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **Integer** | Project ID |  |

### Return type

[**ModelsResponse**](ModelsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_projects

> <ListProjects200Response> list_projects(opts)

List projects

All projects accessible with your API key. Pitch projects, one-off snapshots deleted 90 days after they are created (kept until deleted on a full white-label or embed account), are left out unless pitch is include or only.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
opts = {
  pitch: 'exclude', # String | exclude (default) leaves pitch projects out, include lists them with the tracked projects, only lists pitch projects alone
  output: 'flat' # String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
}

begin
  # List projects
  result = api_instance.list_projects(opts)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->list_projects: #{e}"
end
```

#### Using the list_projects_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListProjects200Response>, Integer, Hash)> list_projects_with_http_info(opts)

```ruby
begin
  # List projects
  data, status_code, headers = api_instance.list_projects_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListProjects200Response>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->list_projects_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pitch** | **String** | exclude (default) leaves pitch projects out, include lists them with the tracked projects, only lists pitch projects alone | [optional][default to &#39;exclude&#39;] |
| **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**ListProjects200Response**](ListProjects200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_project

> <ProjectUpdateResponse> update_project(id, update_project_request)

Update a project profile (Brand Book)

Updates the project name and profile, the same fields as Project Settings: name, brand_name, description, industry, business_model (plus business_model_other when it is OTHER), target_audience, brand_voice, goals, primary_products, matching_names, the additional owned domains (additional_owned_domains) and the Other platforms paths (owned_platform_paths). Send only the fields to change; unknown fields are rejected, and a request is applied whole or not at all. All seven Brand Book fields feed every GEO Writer task and prompt suggestions; only industry, description, and target_audience help Recommendations. A matching_names change re-runs mention/citation matching over the project history in the background, and an additional_owned_domains change reprocesses the past answers that cite an added or removed domain (rematching=true); further edits are rejected while that runs. Only the account owner can send additional_owned_domains: a team member key gets ERR_INSUFFICIENT_PERMISSION and nothing is applied. prompt_limit sets or (null) removes the project's own prompt cap, as in Account Settings > Prompt Limits. Only the account owner or a co-owner whose permissions grant Projects update can send it (Account Settings > Prompt Limits lets any co-owner change it; here a co-owner, like every team member, also needs Projects update): any other team member gets ERR_INSUFFICIENT_PERMISSION, and a key limited to some projects ERR_KEY_PROJECT_SCOPED, with nothing applied. A request that sends only prompt_limit is applied even while a rematch runs. project_type, for accounts billed per project type under a pricing agreement and sent on its own, moves the project to another of the account's types (such as core or lean): the new type's prompt cap applies at once and its price from the next renewal; it follows the prompt_limit rules on who may send it. pitch false, sent on its own, converts a pitch project into a tracked project, like Convert in the app: it keeps its answers and metrics, is no longer deleted, takes a project slot, and its prompts count against the prompt quota and run on the account's schedule from the next run. It cannot be undone and does not give back the month's pitch project. Converting needs the Projects update and create permissions (ERR_INSUFFICIENT_PERMISSION) and a key for the whole account (ERR_KEY_PROJECT_SCOPED); ERR_LIMIT_REACHED, with error.meta.limit, when the account has no project slot or prompts left or the project has more prompts or competitors than the plan allows per project, and ERR_INVALID_PARAM when the project is not a live pitch project. A pitch project's website, brand name, matching names, country, language and prompt limit (and name while it has no brand name) are fixed from creation: changing one returns ERR_INVALID_PARAM, so convert it with pitch false first. Requires a `read_write` scope API key.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
id = 56 # Integer | 
update_project_request = LLMPulse::UpdateProjectRequest.new # UpdateProjectRequest | 

begin
  # Update a project profile (Brand Book)
  result = api_instance.update_project(id, update_project_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->update_project: #{e}"
end
```

#### Using the update_project_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ProjectUpdateResponse>, Integer, Hash)> update_project_with_http_info(id, update_project_request)

```ruby
begin
  # Update a project profile (Brand Book)
  data, status_code, headers = api_instance.update_project_with_http_info(id, update_project_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ProjectUpdateResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->update_project_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **update_project_request** | [**UpdateProjectRequest**](UpdateProjectRequest.md) |  |  |

### Return type

[**ProjectUpdateResponse**](ProjectUpdateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_project_draft

> <ProjectDraftResponse> update_project_draft(id, update_project_draft_request)

Submit a wizard step

Submit one step (details, prompts, competitors, owned_media). Strict forward gating: a step is only accepted when every previous step is complete (`ERR_DRAFT_STATE` otherwise); completed steps can be resubmitted. Responds with the updated draft plus AI suggestions for the next step.

### Examples

```ruby
require 'time'
require 'llmpulse'
# setup authorization
LLMPulse.configure do |config|
  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = LLMPulse::ProjectsApi.new
id = 'id_example' # String | 
update_project_draft_request = LLMPulse::UpdateProjectDraftRequest.new({step: 'details'}) # UpdateProjectDraftRequest | 

begin
  # Submit a wizard step
  result = api_instance.update_project_draft(id, update_project_draft_request)
  p result
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->update_project_draft: #{e}"
end
```

#### Using the update_project_draft_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ProjectDraftResponse>, Integer, Hash)> update_project_draft_with_http_info(id, update_project_draft_request)

```ruby
begin
  # Submit a wizard step
  data, status_code, headers = api_instance.update_project_draft_with_http_info(id, update_project_draft_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ProjectDraftResponse>
rescue LLMPulse::ApiError => e
  puts "Error when calling ProjectsApi->update_project_draft_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_project_draft_request** | [**UpdateProjectDraftRequest**](UpdateProjectDraftRequest.md) |  |  |

### Return type

[**ProjectDraftResponse**](ProjectDraftResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


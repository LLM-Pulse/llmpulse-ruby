# LLMPulse::CreateOnDemandBatchRequestBrand

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  | [optional] |
| **domains** | **Array&lt;String&gt;** | Domains whose citations count as the brand&#39;s. Each covers its whole registrable domain, subdomains included (&#x60;blog.acme.com&#x60; counts citations of &#x60;acme.com&#x60; and &#x60;shop.acme.com&#x60; too), as a tracked project does by default. | [optional] |
| **aliases** | **Array&lt;String&gt;** |  | [optional] |

## Example

```ruby
require 'llmpulse'

instance = LLMPulse::CreateOnDemandBatchRequestBrand.new(
  name: null,
  domains: null,
  aliases: null
)
```


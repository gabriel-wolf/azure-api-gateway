# Azure Identity Security API Gateway

![Status](https://img.shields.io/badge/Status-In_Production-success)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Azure API Management](https://img.shields.io/badge/Azure_API_Management-0078D4)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-0062AD)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-5E5E5E)
![Azure Key Vault](https://img.shields.io/badge/Azure_Key_Vault-0078D4)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

> **Author:** Gabriel Wolf

## Production overview

This **production API gateway** controls access to an enterprise security team's account management and automated identity response workflows. Azure API Management (APIM) enforces access policies for internal applications, engineering tools, and security automation systems.

A shared Azure Function App hosts the identity workflows. The gateway assigns permissions by client group so that access to account lookup and update operations does not automatically grant permission to trigger an automated response.

Reusable Terraform modules manage API definitions, subscriptions, access policies, and backend routing. The configuration also provisions Azure Key Vault and Application Insights. Gateway configuration changes can be deployed independently of the existing APIM service and Function App.

## System architecture

```mermaid
flowchart TB
    subgraph Clients["API consumers"]
        Web["Account management application"]
        Tools["Engineering tools"]
        Automation["Security automation"]
    end

    subgraph Gateway["Azure API Management"]
        AppProduct["Application product"]
        EngProduct["Engineering product"]
        AutoProducts["Automation products"]
        Account["Account management API"]
        Response["Automated response API"]
        BackendAuth["Backend authentication and routing"]
    end

    subgraph App["Shared Azure Function App"]
        AccountFn["Account operations"]
        ResponseFn["Response workflow"]
    end

    Web --> AppProduct
    Tools --> EngProduct
    Automation --> AutoProducts
    AppProduct --> Account
    EngProduct --> Account
    EngProduct --> Response
    AutoProducts --> Response
    Account --> BackendAuth
    Response --> BackendAuth
    BackendAuth --> AccountFn
    BackendAuth --> ResponseFn
    Entra["Microsoft Entra ID"] -. Managed identity token .-> BackendAuth
    Vault["Azure Key Vault"] -. Function key via named value .-> BackendAuth
    Gateway -. Diagnostics .-> Insights["Application Insights"]
```

The production configuration assigns each client group a separate APIM product and subscription. Authorized engineers can access the APIs assigned to the engineering product. The account management application can invoke only the account API, and automation clients can invoke only the response API.

APIM authenticates requests to the shared Function App. APIM obtains a token using its managed identity and supplies a dedicated Function key through a Key Vault-backed named value. The Function App owns the business logic and decides how to process each request.

## Core capabilities

| Capability | Engineering implementation |
| --- | --- |
| Client access | Product policies apply source network restrictions and, where configured, validate Microsoft Entra tokens and caller identities. |
| API authorization | Each configured API checks the subscription's product against its own list of approved products. |
| Operation routing | Three account operations map to one Function handler. Automated response requests go to a separate handler in the same app. |
| Credential handling | Gateway policies remove client subscription credentials and replace caller-supplied Function credentials before forwarding a request. |
| Policy reuse | Terraform composes shared XML fragments for network filtering, identity checks, product authorization, and backend authentication. |
| Operational visibility | APIM sends gateway and API diagnostics to Application Insights for request correlation and error investigation. |

## Request workflow

```mermaid
flowchart LR
    Request["Client request"] --> Product{"Valid subscription and<br/>product policy checks pass?"}
    Product -->|No| Reject["Reject at gateway"]
    Product -->|Yes| API{"Approved product and<br/>permitted source network?"}
    API -->|No| Reject
    API -->|Yes| Auth["Remove subscription header and<br/>obtain backend identity token"]
    Auth --> Route["Set Function key, remove credential<br/>query parameters, and rewrite path"]
    Route --> Function["Invoke the selected Function handler"]
```

For an account lookup, APIM validates the application's subscription, source network, and identity. The account API then checks that the product is approved. The operation policy rewrites the client-facing path to the account handler and supplies the gateway's Function key.

The automated response API excludes the account application's product from its approved list. APIM rejects requests made with that subscription before they reach the response handler.

## Security & Design FAQ

<table>
  <tr>
    <td width="60" align="center"><h2>01</h2></td>
    <td>
      <strong>How is access to individual APIs controlled?</strong>
      <p>Each client group uses a subscription tied to an APIM product. Product associations define which APIs the subscription covers. Each API also checks the product against its own approved list.</p>
<details>
<summary>View implementation</summary>

```xml
<!-- Account API inbound policy -->
<set-variable name="allowedProductIds" value="|account-app|engineering|" />
<include-fragment fragment-id="require-approved-product" />
<!-- Automated response API inbound policy -->
<set-variable name="allowedProductIds" value="|automation|engineering|integration|" />
<include-fragment fragment-id="require-approved-product" />
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>02</h2></td>
    <td>
      <strong>What prevents unauthorized use of a valid subscription key?</strong>
      <p>Subscription keys are only one layer of access control. Requests must also satisfy applicable source network restrictions, product authorization policies, and Microsoft Entra identity validation where configured.</p>
<details>
<summary>View implementation</summary>

```hcl
fragments = ["automation-network", "allowed-identity"]
```

```xml
<validate-azure-ad-token tenant-id="example-tenant"
    header-name="Authorization"
    failed-validation-httpcode="401">
  <audiences>
    <audience>api://example-gateway</audience>
  </audiences>
  <required-claims>
    <claim name="oid" match="any">
      <value>@(context.Variables.GetValueOrDefault&lt;string&gt;("allowedCallerObjectId", ""))</value>
    </claim>
  </required-claims>
</validate-azure-ad-token>
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>03</h2></td>
    <td>
      <strong>Why does the gateway require product-scoped subscriptions?</strong>
      <p>Azure API Management allows subscription keys to be issued for individual products, individual APIs, or all APIs. However, only product-scoped subscriptions enforce product-level security policies. To prevent clients from bypassing these controls, the gateway explicitly rejects requests that are not associated with an approved product.</p>
<details>
<summary>View implementation</summary>

```xml
<fragment>
    <choose>
        <when condition='@{
            if (context.Subscription == null ||
                String.IsNullOrEmpty(context.Subscription.Id) ||
                context.Product == null ||
                !context.Variables.ContainsKey("allowedProductIds"))
            {
                return true;
            }

            string allowed =
                context.Variables["allowedProductIds"] as string;

            string productId = context.Product.Id;

            return String.IsNullOrEmpty(allowed) ||
                   String.IsNullOrEmpty(productId) ||
                   !allowed.Contains("|" + productId + "|");
        }'>
            <return-response>
                <set-status code="403" reason="Forbidden" />
                <set-header name="Content-Type" exists-action="override">
                    <value>application/json</value>
                </set-header>
                <set-body>{"error":"Approved Product subscription required"}</set-body>
            </return-response>
        </when>
    </choose>
</fragment>
```

```powershell
$master = @($subscriptions | Where-Object { $_.id -ieq "$id/subscriptions/master" })
if ($master.Count -ne 1 -or $master[0].properties.state -ne 'suspended') {
    Fail-Check 'Built-in All-access subscription /subscriptions/master must exist and be suspended.'
}
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>04</h2></td>
    <td>
      <strong>How is direct access to the Function App prevented?</strong>
      <p>App Service Authentication restricts the Function App to APIM's managed identity. HTTP triggers also require a Function key. The key alone cannot authorize a direct request.</p>
<details>
<summary>View implementation</summary>

```python
changed.setdefault("platform", {})["enabled"] = True
validation = changed.setdefault("globalValidation", {})
validation["requireAuthentication"] = True
validation["unauthenticatedClientAction"] = "Return401"
validation["excludedPaths"] = []
aad_new = changed.setdefault("identityProviders", {}).setdefault("azureActiveDirectory", {})
aad_new["enabled"] = True
validation_new = aad_new.setdefault("validation", {})
policy = validation_new.setdefault("defaultAuthorizationPolicy", {})
policy["allowedApplications"] = [client_id]
policy.setdefault("allowedPrincipals", {})["identities"] = [object_id]
```

```python
if binding.get("authLevel", "").lower() != "function":
    fail(f"HTTP function {name} must use auth_level=FUNCTION; no source code was modified")
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>05</h2></td>
    <td>
      <strong>How does the gateway authenticate to backend services?</strong>
      <p>APIM uses its managed identity to obtain Microsoft Entra access tokens for the backend. The gateway also supplies a dedicated Function key retrieved through a Key Vault-backed named value. Neither credential needs to be hardcoded into API policies.</p>
<details>
<summary>View implementation</summary>

```xml
<authentication-managed-identity
    resource='@((string)context.Variables["backendAudience"])'
    ignore-error="false" />
<set-header name="x-functions-key" exists-action="override">
  <value>{{example-function-key}}</value>
</set-header>
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>06</h2></td>
    <td>
      <strong>How are client credentials separated from backend credentials?</strong>
      <p>APIM removes the subscription key from the header and query string, deletes the caller's Function code, and overwrites the Function key header. It uses its own managed identity to authenticate to the backend.</p>
<details>
<summary>View implementation</summary>

```xml
<set-header name="Ocp-Apim-Subscription-Key" exists-action="delete" />
<set-query-parameter name="subscription-key" exists-action="delete" />
<set-header name="x-functions-key" exists-action="override">
  <value>{{example-function-key}}</value>
</set-header>
<set-query-parameter name="code" exists-action="delete" />
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>07</h2></td>
    <td>
      <strong>How are backend secrets stored and managed?</strong>
      <p>Azure Key Vault stores the dedicated Function key. Network rules restrict vault access, and separate roles let APIM read secrets and the deployment identity manage them. Purge protection prevents early permanent deletion. APIM references the secret without a version, so key updates require no policy changes.</p>
<details>
<summary>View implementation</summary>

```hcl
resource "azurerm_role_assignment" "gateway_reader" {
  scope                = azurerm_key_vault.apim.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = data.azurerm_api_management.existing.identity[0].principal_id
}
resource "azurerm_role_assignment" "deployment_writer" {
  scope                = azurerm_key_vault.apim.id
  role_definition_name = "Key Vault Secrets Officer"
  principal_id         = data.azurerm_client_config.current.object_id
}
```

```hcl
resource "azurerm_api_management_named_value" "function_key" {
  count               = local.manage_function_secret ? 1 : 0
  name                = local.function_key_named_value
  display_name        = local.function_key_named_value
  resource_group_name = var.context.resource_group
  api_management_name = var.context.apim_name
  secret              = true
  value_from_key_vault {
    secret_id = azurerm_key_vault_secret.function_key[0].versionless_id
  }
}
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>08</h2></td>
    <td>
      <strong>How are security policies consistently enforced across APIs?</strong>
      <p>Shared APIM fragments define network restrictions, identity checks, product authorization, and backend authentication. Terraform templates include the selected fragments in order. Each operation inherits its parent policies through <code>&lt;base /&gt;</code> before applying its own routing rules.</p>
<details>
<summary>View implementation</summary>

```xml
<policies>
  <inbound>
    <base />
%{ for name, value in inputs ~}
    <set-variable name="${name}" value="${value}" />
%{ endfor ~}
%{ for fragment in fragments ~}
    <include-fragment fragment-id="${fragment}" />
%{ endfor ~}
  </inbound>
  <backend><base /></backend>
  <outbound><base /></outbound>
  <on-error><base /></on-error>
</policies>
```

```xml
<inbound>
    <base />
%{ for name, value in variables ~}
    <set-variable name="${name}" value="${value}" />
%{ endfor ~}
%{ for fragment in fragments ~}
    <include-fragment fragment-id="${fragment}" />
%{ endfor ~}
    ${inbound_xml}
  </inbound>
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>09</h2></td>
    <td>
      <strong>How is sensitive information protected in application telemetry?</strong>
      <p>Service-wide gateway diagnostics mask query parameters on incoming and backend requests. The automated response API uses W3C trace correlation and disables request and response body capture. Diagnostics still include client IP addresses.</p>
<details>
<summary>View implementation</summary>

```hcl
# Service-wide request diagnostics
frontend_request {
  data_masking {
    query_params {
      mode  = "Hide"
      value = "*"
    }
  }
}
# Automated response API diagnostics
frontend_request  { body_bytes = 0 }
frontend_response { body_bytes = 0 }
backend_request   { body_bytes = 0 }
backend_response  { body_bytes = 0 }
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>10</h2></td>
    <td>
      <strong>How are insecure configurations prevented before deployment?</strong>
      <p>Terraform rejects an API configuration that lists approved products but makes subscriptions optional. It also reads each approved product's settings and rejects products that allow access without a subscription.</p>
<details>
<summary>View implementation</summary>

```hcl
# API resource
precondition {
  condition     = length(var.allowed_products) == 0 || var.subscription_required
  error_message = "APIs using allowed_products must require subscriptions."
}
# Approved product data source
postcondition {
  condition     = self.subscription_required
  error_message = "An allowed product must require subscriptions."
}
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>11</h2></td>
    <td>
      <strong>How are infrastructure and security policies tested without deploying to Azure?</strong>
      <p>Terraform tests use mock providers to inspect the generated XML and verify that product and network checks precede backend authentication. Python tests simulate Azure responses to check provisioning behavior, including whether a repeat run leaves an existing Function key unchanged.</p>
<details>
<summary>View implementation</summary>

```hcl
assert {
  condition = join(",", flatten(regexall(
    "fragment-id=\"([^\"]+)\"",
    azurerm_api_management_api_policy.this.xml_content
  ))) == join(",", [
    "require-approved-product",
    "internal-network",
    "remove-subscription-header",
    "backend-managed-identity"
  ])
  error_message = "Unexpected API policy fragment order."
}
```

```python
def test_existing_key_is_read_only(self):
    arm = FakeArm(DUMMY)
    self.run_onboard(arm)
    self.assertEqual(arm.puts, [])
    self.assertEqual(arm.key, DUMMY)
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>12</h2></td>
    <td>
      <strong>How are security controls validated in the running environment?</strong>
      <p>A read-only PowerShell validator checks the deployed gateway for overly broad subscriptions, optional subscriptions, and missing policy inheritance. It reports violations and exits with a nonzero status. Terraform plans also show drift in managed resources.</p>
<details>
<summary>View implementation</summary>

```powershell
$subscriptions = @(Get-Collection 'subscriptions')
foreach ($subscription in $subscriptions) {
    $p = $subscription.properties
    $scope = ([string]$p.scope).TrimEnd('/').ToLowerInvariant()
    if ($scope.StartsWith($id.ToLowerInvariant())) { $scope = $scope.Substring($id.Length) }
    if ($p.state -notin @('active', 'suspended', 'submitted', 'rejected', 'cancelled', 'expired')) {
        Fail-Check "Subscription $($subscription.name): missing or unknown state."
    } elseif ($p.state -eq 'active' -and $scope -notmatch '^/products/[^/]+$') {
        Fail-Check "Subscription $($subscription.name): active non-Product scope bypasses Product policies."
    }
    Write-Host "Subscription $($subscription.name): $($p.state)"
}
```

```powershell
foreach ($section in @('inbound', 'backend', 'outbound', 'on-error')) {
    $nodes = @($document.SelectNodes("/policies/$section/*"))
    $bases = @($document.SelectNodes("/policies/$section/base"))
    if ($bases.Count -ne 1 -or $nodes.Count -eq 0 -or $nodes[0].Name -ne 'base') {
        Fail-Check "$Path`: $section must start with one direct <base /> to preserve parent policies."
    }
}
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>13</h2></td>
    <td>
      <strong>How is existing production infrastructure protected during deployments?</strong>
      <p>Terraform uses <code>prevent_destroy</code> on selected resources to block plans that would destroy them while the rule remains in place. Imports bring existing resources under management, and <code>moved</code> blocks preserve their state when module addresses change. Terraform also checks the gateway's managed identity against the expected principal.</p>
<details>
<summary>View implementation</summary>

```hcl
# Lifecycle rule on protected resources
lifecycle {
  prevent_destroy = true
}

moved {
  from = module.apis.azurerm_api_management_api.accounts
  to   = module.apis.module.accounts.azurerm_api_management_api.this
}

data "azurerm_api_management" "existing" {
  name                = local.azure.apim.name
  resource_group_name = local.azure.apim.resourceGroup
  lifecycle {
    postcondition {
      condition     = self.identity[0].principal_id == local.azure.apim.managedIdentityObjectId
      error_message = "Unexpected gateway identity."
    }
  }
}
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>14</h2></td>
    <td>
      <strong>How are backend changes made without disrupting existing clients?</strong>
      <p>Client-facing routes and backend paths are configured separately. APIM rewrites the request path before forwarding it, so a handler can move without changing the route clients call.</p>
<details>
<summary>View implementation</summary>

```hcl
get = {
  display_name  = "Get User"
  method        = "POST"
  frontend_path = "/lookup"
  backend_path  = "/api/accounts"
}
```

```xml
<!-- Template for the client-facing lookup operation -->
<rewrite-uri template="${backend_path}" copy-unmatched-params="true" />
```

</details>
    </td>
  </tr>
  <tr>
    <td align="center"><h2>15</h2></td>
    <td>
      <strong>How does the architecture support new APIs and clients?</strong>
      <p>Reusable Terraform modules define APIs, products, subscriptions, and backend integrations. A new client group can receive a dedicated product with its own network and identity checks. Product associations and API approval lists limit which workflows it can invoke.</p>
<details>
<summary>View implementation</summary>

```hcl
module "response_automation" {
  source            = "../modules/product"
  context           = var.context
  fragment_names    = var.fragment_names
  managed_api_names = var.managed_api_names

  product_id            = "automation"
  display_name          = "Response automation"
  description           = "Access to the automated response API."
  published             = false
  subscription_required = true

  create_subscription       = true
  subscription_display_name = "Response automation"

  apis      = ["response-api"]
  fragments = ["automation-network", "allowed-identity"]
  fragment_inputs = {
    allowedCallerObjectId = "example-client"
  }
}
```

</details>
    </td>
  </tr>
</table>

## How Terraform builds gateway policies

Terraform renders XML policies from three templates. The product template defines caller checks, the API template applies rules shared by all routes, and the operation template maps each route to a backend handler. **Terraform renders the configuration during deployment. APIM evaluates the resulting policies on each request.**

The examples follow an account lookup from its Terraform definition to the request APIM sends to Azure Functions.

### 1. Define a route and generate the APIM operation

Each API declaration supplies an `operations` map to `modules/api`. The map key identifies the operation in Terraform and APIM. The client path and backend path are separate inputs.

<details>
<summary>API inputs and lookup route</summary>

```hcl
allowed_products = ["account-app", "engineering"]

api_fragments = [
  "remove-subscription-header",
  "backend-managed-identity"
]

operations = {
  lookup = {
    display_name  = "Account lookup"
    method        = "POST"
    frontend_path = "/lookup"
    backend_path  = "/api/accounts"
  }
}
```

</details>

In `modules/api/main.tf`, Terraform creates one operation per map entry.

<details>
<summary>APIM operation resource</summary>

```hcl
resource "azurerm_api_management_api_operation" "operations" {
  for_each     = var.operations
  operation_id = each.key
  api_name     = azurerm_api_management_api.this.name
  display_name = each.value.display_name
  method       = each.value.method
  url_template = each.value.frontend_path
}
```

</details>

The operation policy uses the same map key to retrieve `backend_path`. This lets the account API expose several client routes while directing them to one handler. A backend path change can leave the client contract intact.

### 2. Render product policies from ordered fragments

In `modules/product/policies.tf`, the product module passes XML-escaped inputs and an ordered list of fragment names to `templatefile()`. A product managed outside the module retains its existing policy.

<details>
<summary>Product policy template inputs</summary>

```hcl
count = var.create_product ? 1 : 0

xml_content = templatefile("${path.module}/policy.xml.tftpl", {
  inputs    = local.xml_inputs
  fragments = [for name in var.fragments : local.xml_fragments[name]]
})
```

</details>

The inbound section of `modules/product/policy.xml.tftpl` uses two Terraform loops. The first defines variables that the fragments can read. The second includes the fragments in the order supplied by the product.

<details>
<summary>Product inbound policy template</summary>

```xml
<inbound>
  <base />
%{ for name, value in inputs ~}
  <set-variable name="${name}" value="${value}" />
%{ endfor ~}
%{ for fragment in fragments ~}
  <include-fragment fragment-id="${fragment}" />
%{ endfor ~}
</inbound>
```

</details>

For a product with a network check followed by an identity check, the rendered XML takes this form.

<details>
<summary>Rendered product policy</summary>

```xml
<inbound>
  <base />
  <set-variable name="allowedClientId" value="example-client" />
  <include-fragment fragment-id="application-network" />
  <include-fragment fragment-id="allowed-identity" />
</inbound>
```

</details>

The template writes references to shared APIM fragments. The XML implementation of each check lives in `fragments/`, so products can reuse the same check with different inputs.

### 3. Turn approved product IDs into an API authorization check

In `modules/api/main.tf`, a nonempty product list enables the authorization check. Terraform reads each product's metadata and verifies that the product requires a subscription. The API module also rejects an API that enables the check while making its own subscription optional.

<details>
<summary>Terraform condition for approved products</summary>

```hcl
has_product_guard = length(var.allowed_products) > 0
```

</details>

The API module sorts the validated IDs and surrounds each with delimiters. In `api-policy.xml.tftpl`, the conditional inserts the authorization fragment before the network filter and the API's configured fragments.

<details>
<summary>API policy template condition</summary>

```xml
%{ if has_product_guard ~}
  <include-fragment fragment-id="${product_guard_fragment}" />
%{ endif ~}
```

</details>

For the lookup example, the relevant portion of the rendered inbound policy is shown below.

<details>
<summary>Rendered API fragment order</summary>

```xml
<set-variable name="allowedProductIds" value="|account-app|engineering|" />
<include-fragment fragment-id="require-approved-product" />
<include-fragment fragment-id="internal-network" />
<include-fragment fragment-id="remove-subscription-header" />
<include-fragment fragment-id="backend-managed-identity" />
```

</details>

At request time, the fragment first checks for a subscription, product context, and the configured variable. Its final rejection condition uses an APIM C# policy expression.

<details>
<summary>Product ID check in C#</summary>

```csharp
string allowed = context.Variables["allowedProductIds"] as string;
string productId = context.Product.Id;

return String.IsNullOrEmpty(allowed) ||
       String.IsNullOrEmpty(productId) ||
       !allowed.Contains("|" + productId + "|");
```

</details>

The delimiters prevent a partial match. For example, `account` cannot match `account-app`. If the rejection condition evaluates to true, the fragment returns HTTP 403 before backend authentication.

### 4. Resolve backend credentials and rewrite the request path

For a Function backend, `modules/api/backend.tf` reads the Function App authentication settings to determine the token audience. Terraform checks that each operation inherits or declares exactly one managed identity fragment. APIM uses the audience at request time to obtain a token.

<details>
<summary>Managed identity policy fragment</summary>

```xml
<authentication-managed-identity
    resource='@((string)context.Variables["backendAudience"])'
    ignore-error="false" />
```

</details>

The Function key follows a separate path. The APIM named value references a versionless Key Vault secret ID. In `modules/api/policies.tf`, Terraform wraps the named value's display name in double braces for APIM.

<details>
<summary>Terraform named value reference</summary>

```hcl
function_key = "{{${local.effective_function_key_named_value}}}"
```

</details>

The Function branch of `operation-policy.xml.tftpl` receives the reference as `secret` and the operation's route as `backend_path`.

<details>
<summary>Function routing template</summary>

```xml
<set-query-parameter name="subscription-key" exists-action="delete" />
%{ if function_backend ~}
  <set-header name="x-functions-key" exists-action="override">
    <value>${secret}</value>
  </set-header>
  <set-query-parameter name="code" exists-action="delete" />
  <rewrite-uri template="${backend_path}" copy-unmatched-params="true" />
%{ endif ~}
```

</details>

For the lookup operation, Terraform produces the following XML.

<details>
<summary>Rendered lookup operation policy</summary>

```xml
<set-query-parameter name="subscription-key" exists-action="delete" />
<set-header name="x-functions-key" exists-action="override">
  <value>{{example-function-key}}</value>
</set-header>
<set-query-parameter name="code" exists-action="delete" />
<rewrite-uri template="/api/accounts" copy-unmatched-params="true" />
```

</details>

The deployed policy contains the named value reference. APIM resolves it when setting the backend header. The policy removes the client's subscription key and Function code from the query string while preserving unrelated parameters.

### 5. Test the generated XML and reject invalid configurations

The Terraform tests use mock providers to inspect planned policy XML without deploying a gateway. The tests in `tests/api.tftest.hcl` verify the approved product list and the order of policy fragments.

<details>
<summary>Terraform assertion for fragment order</summary>

```hcl
assert {
  condition = (
    strcontains(
      azurerm_api_management_api_policy.this.xml_content,
      "value=\"|engineering|\""
    ) &&
    join(",", flatten(regexall(
      "fragment-id=\"([^\"]+)\"",
      azurerm_api_management_api_policy.this.xml_content
    ))) == join(",", [
      "require-approved-product",
      "internal-network",
      "remove-subscription-header",
      "backend-managed-identity"
    ])
  )
  error_message = "Verify the approved product list and fragment order."
}
```

</details>

A separate test expects the API resource's precondition to fail when an approved product list is paired with optional subscriptions.

<details>
<summary>Terraform test for optional subscriptions</summary>

```hcl
run "guard_rejects_subscription_optional_api" {
  command = plan
  module { source = "./modules/api" }

  variables {
    allowed_products      = ["engineering"]
    subscription_required = false
  }

  expect_failures = [azurerm_api_management_api.this]
}
```

</details>

These tests verify the generated policy and confirm that Terraform rejects invalid configurations before deployment.

## Security and operational design

### Policy inheritance

Product, API, and operation policies begin each section with `<base />` to inherit parent policies. This ordering matters because an operation can define its own route while still applying the product's caller checks and the API's authorization rules.

The API module places the approved-product check before other API fragments. For APIs that enable this check, Terraform rejects configurations that make subscriptions optional or allow products that do not require a subscription.

### Backend authentication and secret management

A Python provisioning utility configures App Service Authentication to accept the gateway's managed identity and creates or reuses a dedicated Function host key. Terraform manages the corresponding Key Vault secret and APIM named value. APIs that use the shared Function key reference a single named value, so key rotation requires no changes to individual policies.

The vault uses role-based access control, network restrictions, and purge protection. APIM receives permission to read secrets. The Terraform deployment identity has a separate role for managing them.

### Diagnostics

The service-wide diagnostic configuration masks query parameters on incoming and backend requests. The automated response API has a separate diagnostic configuration that uses W3C trace correlation and disables request and response body capture for client and backend traffic. Diagnostics include client IP addresses, so telemetry still requires restricted access.

## Production change management and validation

The Terraform configuration preserves existing client routes and uses resource imports and address migrations to bring existing resources under module management. Before managing gateway resources, Terraform checks that the APIM managed identity matches the expected principal. Lifecycle rules protect the vault, registered backend, and diagnostic resources from accidental destruction during a Terraform change.

A read-only PowerShell validator checks the running gateway independently of Terraform state. It flags overly broad subscriptions and missing policy inheritance, including changes made outside Terraform.

| Check | Coverage |
| --- | --- |
| Terraform tests with mock providers | Policy ordering, product associations, subscription requirements, backend registration, shared secret references, and invalid configurations |
| Python unit tests | Function discovery, dedicated key creation and reuse, error redaction, and validation against simulated Azure responses |
| Read-only PowerShell validation | Live subscription scopes, suspension of the built-in all-access subscription, subscription requirements, and policy inheritance across products, APIs, and operations |

The PowerShell validator returns a nonzero exit code when it finds a violation or cannot read required metadata. It can run before and after a deployment without modifying Azure. Its checks cover selected access controls and leave full configuration drift analysis to Terraform.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Infrastructure as code | Terraform, AzureRM, AzAPI |
| Gateway and routing | Azure API Management, XML policy fragments, Terraform templates |
| Backend execution | Azure Functions, App Service Authentication |
| Identity and secrets | Microsoft Entra ID, managed identities, Azure Key Vault |
| Observability | Application Insights, Log Analytics |
| Provisioning and testing | Azure CLI, Python, PowerShell, Terraform tests |

## Repository structure

```text
main.tf             Existing gateway lookup, vault, role assignments, and diagnostics
moved.tf            Terraform resource address migrations
apis/               API definitions, approved products, and operation mappings
products/           Client subscriptions, API associations, and access policies
fragments/          Shared APIM policy fragments and their Terraform definitions
modules/
  api/              API and operation resources, policy templates, and routing
  backend/          Reusable backend registration for HTTPS services
  product/          Product management, subscriptions, and policy composition
config/             Environment-specific Azure configuration
scripts/            Function App provisioning and live gateway validation
tests/              Terraform module tests and Python tests for operational scripts
```

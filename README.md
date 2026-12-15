# Enterprise Identity Security API Gateway

![Status](https://img.shields.io/badge/Status-In_Production-success)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Azure API Management](https://img.shields.io/badge/Azure_API_Management-0078D4)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-0062AD)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-5E5E5E)
![Azure Key Vault](https://img.shields.io/badge/Azure_Key_Vault-0078D4)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

## Production overview

This **production API gateway** controls access to an enterprise security team's account management and automated identity response workflows. Azure API Management (APIM) enforces access policies for internal applications, engineering tools, and security automation systems.

Both workflows run in a shared Azure Function App. The gateway assigns permissions by client group so that access to account lookup and update operations does not automatically grant permission to trigger an automated response.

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

The production configuration assigns each client group a separate APIM product and subscription. Authorized engineers can access both APIs. The account management application can invoke only the account API, and automation clients can invoke only the response API.

Both APIs authenticate to the same Function App. APIM obtains a token using its managed identity and supplies a dedicated Function key through a Key Vault-backed named value. The Function App owns the business logic and decides how to process each request.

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
flowchart TD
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

**What prevents an application authorized for account management from triggering an automated security response?**

Each client group uses a subscription associated with a specific APIM product. Each API independently enforces an approved-product list, preventing clients from accessing APIs outside their assigned permissions.

**What happens if someone obtains a valid API subscription key?**

A subscription key alone does not guarantee access. Requests must also satisfy applicable source network restrictions, approved-product checks, and Microsoft Entra identity validation where configured.

**What prevents an all-access or API-scoped subscription from bypassing product-level security?**

The API policy returns HTTP 403 when a request lacks an approved product context. The read-only validator flags active subscriptions outside product scope and verifies that the built-in all-access subscription is suspended.

**What prevents someone from bypassing APIM and calling the Function App directly?**

The Function App is configured to accept requests only from the API gateway's managed identity through Microsoft Entra authentication. A Function key is required as an additional security layer, but possession of that key alone cannot bypass the managed identity requirement.

**How does APIM authenticate to backend services without storing credentials in its policy definitions?**

APIM uses its managed identity to obtain Microsoft Entra access tokens. The additional Function key is retrieved through a Key Vault-backed named value rather than embedded directly in the policy.

**What prevents clients from injecting their own backend credentials?**

APIM removes client subscription credentials and Function key query parameters before forwarding requests. It replaces the Function key header with its configured backend credential and uses its own managed identity for backend authentication.

**How can backend credentials be updated without rewriting API policies?**

API policies reference a Key Vault-backed named value instead of a hardcoded secret. The versionless secret reference allows APIM to retrieve updated secret versions without changing the underlying policies.

**What prevents unauthorized access to stored secrets?**

Azure Key Vault enforces role-based access control and network restrictions. APIM receives permission to read secrets, while the infrastructure deployment identity receives separate secret management permissions. Purge protection prevents permanent deletion during the retention period.

**How are both client-specific and API-specific restrictions enforced?**

Product policies define the conditions under which a particular client may connect, while API policies independently determine which products may access that API. A request must satisfy both sets of requirements before reaching the backend.

**What prevents individual API operations from skipping security checks?**

Operation policies inherit their parent policies through APIM's `<base />` element. This allows individual operations to customize routing without removing inherited authentication and authorization requirements. A read-only validator checks for missing policy inheritance.

**How is sensitive account information protected in diagnostic logs?**

Service-wide diagnostics mask request query parameters, and the automated response API explicitly disables request and response body capture. This preserves operational visibility while reducing the risk of exposing sensitive account information and credentials.

**What happens if a developer accidentally makes subscriptions optional on a protected API?**

Terraform rejects configurations that combine approved-product enforcement with optional subscriptions. It also verifies that approved products themselves require subscriptions.

**How is the correct order of security controls verified before deployment?**

Terraform tests inspect the generated XML policies using mock providers. These tests verify that product authorization and network restrictions appear before backend authentication, without deploying or modifying Azure resources.

**How are security misconfigurations detected when someone makes changes directly in the Azure portal?**

A read-only PowerShell validator independently examines the deployed gateway for overly permissive subscriptions, missing policy inheritance, and other selected access-control violations. Terraform plans also reveal drift in managed resources.

**What prevents infrastructure deployments from accidentally destroying critical production resources?**

Terraform lifecycle protections guard selected critical resources against accidental destruction. Resource imports and state address migrations also allow existing infrastructure to be brought under modular management without unnecessary recreation.

**How is the correct backend authentication identity maintained during infrastructure changes?**

Terraform verifies that the existing APIM managed identity matches the expected principal before managing gateway resources. This helps prevent deployment against an unintended gateway identity.

**How can backend implementations change without breaking client integrations?**

Client-facing API routes are defined independently of backend paths. APIM rewrites incoming requests to the appropriate backend handler, allowing backend routing changes without requiring clients to update their integrations.

**How can new applications or automation workflows be onboarded without granting excessive permissions?**

New clients can receive dedicated products, subscriptions, and access policies. API associations and approved-product lists determine exactly which APIs those clients may invoke.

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

Together, these tests check both the policy that Terraform would publish and a configuration that must stop before deployment.

## Security and operational design

### Policy inheritance

Product, API, and operation policies begin each section with `<base />` to inherit parent policies. This ordering matters because an operation can define its own route while still applying the product's caller checks and the API's authorization rules.

The API module places the approved-product check before other API fragments. For APIs that enable this check, Terraform rejects configurations that make subscriptions optional or allow products that do not require a subscription.

### Backend authentication and secret management

A Python provisioning utility configures App Service Authentication to accept the gateway's managed identity and creates or reuses a dedicated Function host key. Terraform manages the corresponding Key Vault secret and APIM named value. Both APIs reference the same named value, so they share one credential lifecycle.

The vault uses role-based access control, network restrictions, and purge protection. APIM receives permission to read secrets. The Terraform deployment identity has a separate role for managing them.

### Diagnostics

The service-wide diagnostic configuration masks query parameters on incoming and backend requests. The automated response API has a separate diagnostic configuration that uses W3C trace correlation and captures zero bytes of request and response bodies on both sides of the gateway. Diagnostics include client IP addresses, so telemetry still requires restricted access.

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

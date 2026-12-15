# Enterprise Identity Security API Gateway

![Status](https://img.shields.io/badge/Status-In_Production-success)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Azure API Management](https://img.shields.io/badge/Azure_API_Management-0078D4)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-0062AD)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-5E5E5E)
![Azure Key Vault](https://img.shields.io/badge/Azure_Key_Vault-0078D4)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE)

## Production overview

I designed and implemented this Azure API Management (APIM) gateway for an enterprise security team. **The gateway is in production**, controlling access to account management and automated identity response workflows.

The organization's account management application, internal engineering tools, and security automation systems use the same Azure Function App. Each requires different privileges. I separated access by client group at the gateway so that permission to look up or update an account does not automatically grant permission to trigger an automated response.

I built reusable Terraform modules to manage API definitions, subscriptions, access policies, and backend routing. The configuration also provisions Azure Key Vault and Application Insights. These changes can be deployed independently of the existing APIM service and Function App.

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

I also built a read-only PowerShell validator to check the running gateway independently of Terraform state. It can flag broad subscriptions and missing policy inheritance even when someone made the change outside Terraform.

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

### Publication notes

This write-up describes the production architecture. To protect the organization's confidentiality, it uses generic client and service names and omits tenant and resource identifiers, network ranges, endpoint addresses, and credentials.

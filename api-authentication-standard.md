---
title: "HTTP API Authentication and Authorisation Standard"
id: API-002
category: coding-standard
domain: ".NET"
technology:
  - C#
  - ASP.NET Core
  - OAuth 2.0
  - OpenID Connect
status: approved
authority: mandatory
version: 1.2
owner: Engineering
created: 2026-12-09
last-reviewed: 2026-12-09
applies-to:
  - HTTP API Ports of .NET products whose system adopts this standard
tags:
  - dotnet
  - aspnet-core
  - http
  - security
  - authentication
  - authorisation
  - jwt
related:
  - API-001
  - ARCH-001
  - CODE-001
  - API-006
---

# API-002 — HTTP API Authentication and Authorisation Standard

## 1. Purpose

Define how HTTP API Ports authenticate callers and authorise their requests.

## 2. Scope

This standard is optional. It applies only to HTTP API Ports of systems that adopt it. A system adopts it by recording the adoption as defined in API-001 section 8.

Where it is adopted, it applies alongside API-001 — .NET API Coding Standard, ARCH-001 — .NET Product Architecture Standard and CODE-001 — .NET Coding Standards, and all of its rules are mandatory.

## 3. Normative language

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are used as normative requirements.

- **MUST / MUST NOT**: Mandatory requirements.
- **SHOULD / SHOULD NOT**: Expected practice unless there is a justified reason to deviate.
- **MAY**: Optional practice.

## 4. Authentication

1. Every API MUST require authentication for every endpoint, unless an endpoint is intentionally public.
2. Authentication MUST use OAuth 2.0 bearer tokens in JWT format, issued by the organisation's OpenID Connect identity provider, for example Microsoft Entra ID. Tokens MUST be validated with `Microsoft.AspNetCore.Authentication.JwtBearer`, or `Microsoft.Identity.Web` where the identity provider is Microsoft Entra ID.
3. Token validation MUST check the issuer, audience, lifetime and signature. None of these checks may be disabled in any environment.
4. Calls from other services MUST use the OAuth 2.0 client credentials flow, or a managed identity where the hosting platform provides one.
5. API keys, basic authentication and custom token schemes MUST NOT be used without an ADR.
6. Identity provider settings, such as authority and audience, MUST be supplied through configuration.
7. Authentication settings and registration MUST be placed in the shared security infrastructure of the API Port, for example `Infrastructure/Security/` (ARCH-001 section 4.4).
8. Framework constants MUST be used for registered claim names and scheme names, for example `JwtRegisteredClaimNames.Sub` and `JwtBearerDefaults.AuthenticationScheme` (CODE-001 section 4.6).

## 5. Authorisation

1. A fallback authorisation policy that requires an authenticated caller MUST be configured, so that endpoints are protected by default.
2. Intentionally public endpoints MUST be marked with `AllowAnonymous`, and the reason MUST be documented.
3. Every protected endpoint MUST declare a named authorisation policy with `RequireAuthorization`. A policy used by one feature MUST have its name and scope defined as constants in that feature's `Constants` folder and MUST be registered by that feature's extension block. A policy used by more than one feature MUST be defined and registered in the shared security infrastructure.
4. Policies MUST check scopes for delegated access and app roles for service access. Role and claim checks MUST NOT be written in endpoint handlers.
5. Endpoint policies decide whether the caller may use the operation. Whether the caller may act on a particular resource is a business rule, enforced by the Product and reported as an `Error.Forbidden` Product error (ARCH-001 section 5.5.2), which API-001 section 9.5 maps to `403 Forbidden`.
6. Authentication MUST NOT be treated as a substitute for authorisation.
7. Every request MUST be authorised, even where resources are identified by GUIDs that are hard to guess (API-001 section 5.2.1).

Example of a feature-owned policy:

```csharp
namespace MyProduct.Api.Features.Customers.Constants;

internal static class CustomerPolicyConstants
{
    internal const string Read = "Customers.Read";
    internal const string ReadScope = "customers.read";
}
```

```csharp
customers
    .MapGet(CustomerRouteConstants.Get, GetCustomerEndpoint.HandleAsync)
    .WithName(CustomerEndpointNameConstants.Get)
    .RequireAuthorization(CustomerPolicyConstants.Read);
```

## 6. Status codes and errors

| Status | Usage |
|---|---|
| 401 Unauthorized | Authentication required or unsuccessful |
| 403 Forbidden | Authenticated caller lacks permission for the operation, or a Product `Error.Forbidden` |

1. `401 Unauthorized` and `403 Forbidden` produced by authentication and authorisation middleware are not Product errors and MUST NOT be routed through the Product error mapping (API-001 section 9.5).
2. These responses MUST be problem details, as API-001 section 9.6 requires for every framework-generated error.

## 7. Caller identity in other API behaviour

Where this standard is adopted, the authenticated caller is the caller identity used by the following API-001 rules:

1. Where API-006 is also adopted, idempotency keys MUST be scoped to the authenticated caller and the endpoint. A key MUST NOT match, or return the stored response of, a request from a different caller (API-006 section 4).
2. A long-running operation MUST only be visible to the caller who started it. Other callers MUST receive `404 Not Found` (API-001 section 5.8.3).
3. Rate limiting MUST be partitioned by authenticated caller (API-001 section 11.4).
4. Conditional reads MUST NOT be used to bypass authorisation. Where API-005 is also adopted, a `304 Not Modified` MUST only be returned to a caller who would have received the resource.

## 8. OpenAPI

1. Authentication requirements MUST be represented accurately in the OpenAPI document, including the security scheme and the scopes or roles each operation requires.
2. For APIs that are not public, the OpenAPI document endpoint MUST require authentication.

## 9. Testing

1. Acceptance tests MUST authenticate with JWTs signed by a test key that the test configuration adds as a trusted issuer.
2. The JWT bearer handler MUST NOT be replaced, and authorisation MUST NOT be bypassed in acceptance tests.
3. Tests MUST confirm that a request without a token, or with an invalid, expired or wrongly addressed token, returns `401`.
4. Tests MUST confirm that a caller without the required scope or role receives `403`.
5. Tests MUST confirm that every endpoint not marked `AllowAnonymous` rejects anonymous requests.
6. Where idempotency keys or long-running operations are supported, tests MUST confirm that one caller cannot see another caller's stored responses or operations.

## 10. Prohibited practices

The following are not permitted:

- Disabling issuer, audience, lifetime or signature validation of tokens.
- Using API keys, basic authentication or custom token schemes without an ADR.
- Leaving endpoints without an explicit authorisation policy or `AllowAnonymous`.
- Writing role or claim checks in endpoint handlers.
- Routing `401` and `403` from authentication and authorisation middleware through the Product error mapping.
- Replacing the authentication handler or bypassing authorisation in acceptance tests.

## 11. Exceptions

Exceptions to this standard MUST be justified by a technical requirement and SHOULD be recorded in an ADR.

## 12. Compliance

All HTTP API Ports of systems that adopt this standard MUST comply with it. Code reviews SHOULD check that every endpoint has an explicit policy or `AllowAnonymous`, and that token validation is not weakened.

## 13. Related documents

- API-001 — .NET API Coding Standard
- ARCH-001 — .NET Product Architecture Standard
- CODE-001 — .NET Coding Standards

## 14. Change history

| Version | Change |
|---|---|
| 1.0 | Moved authentication and authorisation out of API-001 (sections 10.1, 11.1, 11.2, 11.7 and 13) into an optional standard |
| 1.1 | Placed feature-owned policy constants in the feature's `Constants` folder |
| 1.2 | Used the operation-named route constant and declared constants `internal` in examples (API-001 section 5.3, CODE-001 section 4.1) |

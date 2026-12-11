---
title: "HTTP API Versioning Standard"
id: API-004
category: coding-standard
domain: ".NET"
technology:
  - C#
  - ASP.NET Core
  - Asp.Versioning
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
  - versioning
  - breaking-changes
  - deprecation
related:
  - API-001
  - ARCH-001
---

# API-004 — HTTP API Versioning Standard

## 1. Purpose

Define how HTTP API Ports are versioned, what counts as a breaking change, and how versions are deprecated and retired.

## 2. Scope

This standard is optional. It applies only to HTTP API Ports of systems that adopt it. A system adopts it by recording the adoption as defined in API-001 section 8.

Where it is adopted, it applies alongside API-001 — .NET API Coding Standard, and all of its rules are mandatory.

## 3. Normative language

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are used as normative requirements.

- **MUST / MUST NOT**: Mandatory requirements.
- **SHOULD / SHOULD NOT**: Expected practice unless there is a justified reason to deviate.
- **MAY**: Optional practice.

## 4. Strategy

1. Every API MUST be versioned from its first release.
2. The API version MUST be expressed using one of the following methods:
   - URL path: a segment immediately before the resource path, for example `/v1/customers`.
   - Query string: the `api-version` parameter, for example `/customers?api-version=v1`.
3. Each API MUST use exactly one versioning method for all of its endpoints. URL path and query-string versioning MUST NOT be mixed within an API, and an API MUST NOT accept the version by both methods.
4. Header and media-type versioning MUST NOT be used.
5. Versions MUST be major versions only. Minor versions MUST NOT be used. Versions MUST be written as `v` followed by an integer (`v1`, `v2`) for both methods, so that the same version value appears in the URL path (`/v1/customers`) and the query string (`api-version=v1`).
6. A major version applies to the API as a whole. Individual endpoints MUST NOT be versioned independently of the rest of the API.
7. Requests without a version, or with an unsupported version, MUST NOT be routed to a default version.
8. Operational endpoints such as health checks MUST NOT be versioned.
9. Every versioned route in API-001, including the operation status resource (API-001 section 5.8.3), carries the version using the API's chosen method.

Example routes using URL path versioning:

```text
GET    /v1/customers
QUERY  /v1/customers
GET    /v1/customers/{customerId:guid}
POST   /v1/customers
PUT    /v1/customers/{customerId:guid}
PATCH  /v1/customers/{customerId:guid}
DELETE /v1/customers/{customerId:guid}
GET    /v1/operations/{operationId:guid}
```

APIs using query-string versioning use the same paths without the version segment, for example `GET /customers?api-version=v1`.

## 5. Breaking and non-breaking changes

1. Breaking changes MUST NOT be introduced into a published version. A breaking change MUST be released in a new major version.
2. The following are breaking changes:
   - Removing or renaming an endpoint, route, parameter, header or contract property.
   - Changing the type, format or meaning of an existing property or parameter.
   - Making an optional request property or parameter required.
   - Adding a new required request property or parameter.
   - Adding validation rules that reject requests that were previously accepted.
   - Removing or renaming a value in a fixed set of values.
   - Changing or removing a Product error code (ARCH-001 section 5.5.1).
   - Changing the status codes, headers or error responses returned for an existing scenario.
   - Changing authentication or authorisation requirements in a way that rejects previously permitted callers.
3. The following are non-breaking and MAY be made within a published version:
   - Adding a new endpoint.
   - Adding an optional request property or parameter.
   - Adding a property to a response contract, because consumers are required to ignore unknown properties (API-001 section 6.3).
   - Adding a value to a fixed set of values, because consumers are required to tolerate unknown values (API-001 section 6.4.4).
   - Relaxing a validation rule.
4. Where it is unclear whether a change is breaking, it MUST be treated as breaking.

## 6. Route constants

1. Where URL path versioning is used, the API version route segment MUST be defined once, in the shared versioning infrastructure, for example `Infrastructure/Versioning/`, and applied through versioned route groups.
2. The version segment MUST NOT be repeated in each feature's route templates (API-001 section 5.3).

Example:

```csharp
namespace MyProduct.Api.Infrastructure.Versioning;

internal static class ApiVersionConstants
{
    internal const string VersionSegment = "/v{version:apiVersion}";
    internal const string VersionRouteValue = "version";
    internal const string Version1RouteValue = "1";
}
```

## 7. Implementation

1. Versioning MUST be implemented using the `Asp.Versioning.Http` package, with `Asp.Versioning.Mvc.ApiExplorer` for OpenAPI integration.
2. Versioning MUST be configured centrally at startup.
3. `ReportApiVersions` MUST be enabled so that responses include the `api-supported-versions` and `api-deprecated-versions` headers.
4. `AssumeDefaultVersionWhenUnspecified` MUST NOT be enabled.
5. `ApiVersionReader` MUST be set explicitly to a single reader that matches the API's chosen method: `UrlSegmentApiVersionReader` or `QueryStringApiVersionReader`. The library default, which accepts more than one method, MUST NOT be relied on.
6. Endpoints MUST be registered through versioned route groups. Where URL path versioning is used, the group MUST use the version segment constant from the shared versioning infrastructure (section 6).
7. Each published version MUST have its own OpenAPI document.
8. API versions are a Port concern. The Product MUST NOT reference or depend on API versions.
9. Different API versions SHOULD map to the same Product feature through version-specific request and response contracts. Product behaviour MUST NOT be duplicated per version.
10. Version-specific contracts SHOULD be introduced only when a second version exists. They MUST then be placed in a version subfolder within the use case, for example `Features/Customers/Create/V2/`.
11. Where CORS is enabled, `api-supported-versions`, `api-deprecated-versions`, `Deprecation` and `Sunset` MUST be included in `Access-Control-Expose-Headers`.

Example using URL path versioning:

```csharp
builder.Services
    .AddApiVersioning(options =>
    {
        options.ReportApiVersions = true;
        options.ApiVersionReader = new UrlSegmentApiVersionReader();
    })
    .AddApiExplorer(options =>
    {
        options.GroupNameFormat = "'v'V";
        options.SubstituteApiVersionInUrl = true;
    });

var customers = app
    .NewVersionedApi(CustomerRouteConstants.ApiName)
    .MapGroup(ApiVersionConstants.VersionSegment + CustomerRouteConstants.Group)
    .HasApiVersion(1);
```

Example using query-string versioning:

```csharp
builder.Services
    .AddApiVersioning(options =>
    {
        options.ReportApiVersions = true;
        options.ApiVersionReader = new QueryStringApiVersionReader();
    })
    .AddApiExplorer(options =>
    {
        options.GroupNameFormat = "'v'V";
    });

var customers = app
    .NewVersionedApi(CustomerRouteConstants.ApiName)
    .MapGroup(CustomerRouteConstants.Group)
    .HasApiVersion(1);
```

## 8. Deprecation and retirement

1. A version MUST be marked as deprecated before it is retired.
2. Deprecated versions MUST return the `Deprecation` header and SHOULD return the `Sunset` header with the planned retirement date.
3. Deprecation MUST be communicated to known consumers and recorded in the OpenAPI document for that version.
4. A deprecated version MUST remain available until its published sunset date.
5. The number of concurrently supported major versions MUST NOT be limited by this standard. Each version remains supported until it is deliberately deprecated and retired.
6. Retired versions MUST be removed from the API, including their routes, contracts and OpenAPI documents.

## 9. Testing

1. Each supported API version MUST be covered by acceptance tests.
2. Tests MUST confirm that requests without a version, or with an unsupported version, are not served.
3. Tests MUST confirm that deprecated versions return the `Deprecation` and `Sunset` headers.
4. Tests MUST confirm that the API does not accept a version through any method other than its chosen one.
5. Tests MUST confirm that operational endpoints such as health checks are served without a version.

## 10. Prohibited practices

The following are not permitted:

- Introducing breaking changes into a published API version.
- Versioning through headers or media types.
- Mixing URL path and query-string versioning within an API, or accepting the version by both methods.
- Using minor versions, or versioning endpoints independently.
- Routing unversioned requests to a default API version.
- Repeating the version segment in each feature's route templates.
- Referencing API versions from the Product.

## 11. Exceptions

Exceptions to this standard MUST be justified by a technical requirement and SHOULD be recorded in an ADR.

## 12. Compliance

All HTTP API Ports of systems that adopt this standard MUST comply with it. Code reviews SHOULD check every contract change against section 5.

## 13. Related documents

- API-001 — .NET API Coding Standard
- ARCH-001 — .NET Product Architecture Standard

## 14. Change history

| Version | Change |
|---|---|
| 1.0 | Moved API versioning out of API-001 (sections 5.2.1, 5.3 and 10.2) into an optional standard |
| 1.1 | Declared constants `internal` in examples (CODE-001 section 4.1) |
| 1.2 | Referred to fixed sets of values rather than enums (API-001 section 6.4.4) |

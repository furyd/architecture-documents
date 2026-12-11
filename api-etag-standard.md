---
title: "HTTP API Concurrency and ETag Standard"
id: API-005
category: coding-standard
domain: ".NET"
technology:
  - C#
  - ASP.NET Core
status: approved
authority: mandatory
version: 1.0
owner: Engineering
created: 2026-12-09
last-reviewed: 2026-12-09
applies-to:
  - HTTP API Ports of .NET products whose system adopts this standard
tags:
  - dotnet
  - aspnet-core
  - http
  - concurrency
  - etag
  - conditional-requests
  - optimistic-concurrency
related:
  - API-001
  - ARCH-001
  - SQL-001
---

# API-005 — HTTP API Concurrency and ETag Standard

## 1. Purpose

Define how HTTP API Ports protect datastore-backed resources from lost updates, using resource versions exposed as ETags and conditional requests.

## 2. Scope

This standard is optional. It applies only to HTTP API Ports of systems that adopt it. A system adopts it by recording the adoption as defined in API-001 section 8.

Where it is adopted, it applies alongside API-001 — .NET API Coding Standard, ARCH-001 — .NET Product Architecture Standard and SQL-001 — SQL Server Database Standard, and all of its rules are mandatory.

The Product's `Error.VersionMismatch` and the translation of datastore concurrency failures into it are defined in ARCH-001 section 5.5. SQL Server concurrency mechanisms are defined in SQL-001 section 12.

## 3. Normative language

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are used as normative requirements.

- **MUST / MUST NOT**: Mandatory requirements.
- **SHOULD / SHOULD NOT**: Expected practice unless there is a justified reason to deviate.
- **MAY**: Optional practice.

## 4. Version requirements

1. When an API feature uses a datastore to persist mutable data, write operations MUST implement version handling.
2. Version handling MUST prevent a caller from unintentionally overwriting changes made by another caller.
3. Write operations MUST verify that the version being modified matches the expected version.
4. The expected version MUST be supplied by the caller in `If-Match` (section 5.2).
5. A write using a stale version MUST be rejected.
6. Version conflicts MUST NOT be silently overwritten or automatically retried without an explicit conflict-resolution strategy.
7. Version handling MUST apply to all relevant write operations, including updates, partial updates and deletes.
8. Creation operations MUST establish the initial version where the datastore or concurrency strategy requires it.

## 5. HTTP representation

### 5.1 ETags

1. Every resource whose writes are version-checked (section 4) MUST expose its version as an HTTP entity tag (ETag).
2. ETags MUST be strong ETags. Weak ETags (`W/"..."`) MUST NOT be used, because `If-Match` requires strong comparison.
3. The ETag value MUST be derived from the datastore version, for example a SQL Server `ROWVERSION` or EF Core concurrency token, and MUST change whenever the resource changes.
4. The ETag value MUST be the version encoded as unpadded base64url and enclosed in double quotes, for example `"AAAAAAAAB9E"`.
5. ETag values MUST be treated as opaque by consumers. The API documentation MUST state that consumers must not parse or construct them.
6. The version value MUST NOT appear in request or response bodies, except as permitted by rule 8.
7. The `ETag` header MUST be returned on:
   - `200 OK` responses to `GET` for a single resource.
   - `201 Created` responses, containing the version of the created resource.
   - `200 OK` responses to successful `PUT` and `PATCH`, containing the new version.
8. Items in collection responses MAY include an `eTag` property whose value is identical to the item's `ETag` header value, so that consumers can update an item without first retrieving it.
9. Version values MUST NOT be treated as security credentials or authorisation mechanisms.

### 5.2 Conditional writes

1. `PUT`, `PATCH` and `DELETE` requests to a versioned resource MUST include an `If-Match` header. `POST` requests that change an existing versioned resource, such as `POST /orders/{orderId:guid}/cancel`, MUST also include it.
2. A request that requires `If-Match` and does not include it MUST be rejected with `428 Precondition Required`.
3. `If-Match` MUST contain exactly one strong ETag. A request whose `If-Match` contains `*`, a weak ETag, more than one ETag or a malformed value MUST be rejected with `400 Bad Request`.
4. A request whose `If-Match` ETag does not match the current version MUST be rejected with `412 Precondition Failed`.
5. The check MUST be performed by the datastore as part of the write (section 6). The API MUST NOT read the current version, compare it and then write.
6. The API Port MUST decode the `If-Match` ETag into the Product's version value and pass it to the Product feature. The Product MUST NOT receive or parse HTTP headers.
7. The `If-Match` presence and format checks in rules 2 and 3 MUST be implemented as a reusable endpoint filter applied to every endpoint that requires it, not repeated in endpoint handlers.

### 5.3 Conditional reads

1. `GET` requests for a single versioned resource SHOULD support `If-None-Match`.
2. When the `If-None-Match` ETag matches the current version, the API MUST return `304 Not Modified` with the `ETag` header and no body.
3. Conditional reads MUST NOT be used to bypass authorisation. A `304` MUST only be returned to a caller who would have received the resource.
4. ETags and conditional requests are the primary caching mechanism for APIs. Responses to authenticated requests that carry `Cache-Control: private, no-cache` (API-001 section 11.5) are revalidated with `If-None-Match`.

### 5.4 Status codes

| Status | Usage |
|---|---|
| 304 Not Modified | Conditional `GET` whose `If-None-Match` matches the current ETag |
| 400 Bad Request | `If-Match` contains `*`, a weak ETag, more than one ETag or a malformed value |
| 412 Precondition Failed | The `If-Match` ETag does not match the current resource version |
| 428 Precondition Required | A write to a versioned resource was sent without `If-Match` |

### 5.5 Error mapping

Where this standard is adopted, the Product error mapping in API-001 section 9.5 MUST map `Error.VersionMismatch` to `412 Precondition Failed` when the version was supplied in `If-Match`, and to `409 Conflict` otherwise.

```csharp
Error.VersionMismatch when request.Headers.IfMatch.Count > 0 => StatusCodes.Status412PreconditionFailed,
Error.VersionMismatch => StatusCodes.Status409Conflict,
```

### 5.6 Interaction with other API-001 rules

1. A successful `PATCH` MUST return the new `ETag` with its `200 OK` response (API-001 section 5.6.2).
2. `PATCH` requests to versioned resources MUST include `If-Match` (section 5.2).
3. An empty patch document (`{}`) MUST NOT change the resource's version.
4. Retries of `PUT`, `PATCH`, `DELETE` and state-changing `POST` requests to existing versioned resources are protected by `If-Match`. A retry after a successful first attempt receives `412 Precondition Failed`, or `404 Not Found` for a `DELETE`, instead of applying the change twice.
5. The API documentation MUST explain to consumers that, after a `412` or `404` on a retry, they should retrieve the resource to confirm whether the first attempt succeeded.

### 5.7 Implementation

1. Encoding and decoding ETags MUST be implemented once, in the API Port, as shared API infrastructure.
2. The Product MUST expose the resource version as its own type. ETag formatting is an API concern and MUST NOT appear in the Product.
3. Where CORS is enabled, `ETag` MUST be included in `Access-Control-Expose-Headers`, and `If-Match` and `If-None-Match` MUST be included in the allowed request headers.
4. The OpenAPI document MUST describe the `ETag` response header, the required `If-Match` request header, and the `412` and `428` responses for each endpoint they apply to.

Example of the shared ETag conversion in the API Port:

```csharp
namespace MyProduct.Api.Infrastructure.Concurrency;

public static class EntityTag
{
    public static string From(ResourceVersion version) =>
        $"\"{Base64Url.EncodeToString(version.Value)}\"";

    public static bool TryParse(string? headerValue, out ResourceVersion version)
    {
        version = default;

        if (headerValue is null
            || headerValue.Length < 3
            || headerValue[0] != '"'
            || headerValue[^1] != '"')
        {
            return false;
        }

        var encodedVersion = headerValue[1..^1];

        if (!Base64Url.IsValid(encodedVersion))
        {
            return false;
        }

        version = new ResourceVersion(Base64Url.DecodeFromChars(encodedVersion));
        return true;
    }
}
```

Example of an update request and its responses:

```text
GET /customers/7f1c2e9a-3b4d-4e5f-8a6b-1c2d3e4f5a6b
200 OK
ETag: "AAAAAAAAB9E"

PUT /customers/7f1c2e9a-3b4d-4e5f-8a6b-1c2d3e4f5a6b
If-Match: "AAAAAAAAB9E"
200 OK
ETag: "AAAAAAAAB-I"

PUT /customers/7f1c2e9a-3b4d-4e5f-8a6b-1c2d3e4f5a6b
If-Match: "AAAAAAAAB9E"
412 Precondition Failed
```

## 6. Datastore implementation

1. The datastore implementation MUST enforce concurrency checks rather than relying solely on API-side comparisons.
2. Version checks and writes MUST be atomic.
3. The implementation MUST use the appropriate concurrency mechanism for the selected datastore.
4. EF Core concurrency tokens, database row versions or equivalent datastore mechanisms SHOULD be used where appropriate.
5. Stored procedure implementations MUST include equivalent version checks as part of the write operation.
6. Concurrency failures MUST be translated into consistent API responses through the Product error mapping (section 5.5).
7. The API MUST NOT expose datastore-specific concurrency implementation details as part of its public contract.

## 7. Testing

1. Version conflict scenarios MUST be tested for datastore-backed write operations.
2. ETag behaviour MUST be tested for every versioned resource, including:
   - The `ETag` header is returned on single-resource `GET`, `201 Created`, and successful `PUT` and `PATCH` responses.
   - A write without `If-Match` returns `428`.
   - A write with `*`, a weak ETag, more than one ETag or a malformed value returns `400`.
   - A write with a stale ETag returns `412` and does not change the resource.
   - `If-None-Match` with the current ETag returns `304` where conditional reads are supported.

## 8. Prohibited practices

The following are not permitted:

- Allowing datastore-backed write operations to bypass version checks.
- Using weak ETags for versioned resources.
- Accepting `If-Match: *` as a version for writes.
- Comparing versions in the API instead of in the datastore write.
- Passing HTTP headers or ETag strings to the Product.
- Putting the version in request or response bodies, other than the optional `eTag` property of collection items.
- Silently overwriting newer datastore values.

## 9. Exceptions

Exceptions to this standard MUST be justified by a technical requirement and SHOULD be recorded in an ADR.

## 10. Compliance

All HTTP API Ports of systems that adopt this standard MUST comply with it.

## 11. Related documents

- API-001 — .NET API Coding Standard
- ARCH-001 — .NET Product Architecture Standard
- SQL-001 — SQL Server Database Standard

## 12. Change history

| Version | Change |
|---|---|
| 1.0 | Moved datastore versioning, ETags and conditional requests out of API-001 (sections 5.6, 5.7, 8, 12.6 and 13) into an optional standard |

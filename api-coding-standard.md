---
title: ".NET API Coding Standard"
id: API-001
category: coding-standard
domain: ".NET"
technology:
  - C#
  - ASP.NET Core
  - Minimal APIs
status: approved
authority: mandatory
version: 1.25
owner: Engineering
created: 2026-12-07
last-reviewed: 2026-12-09
applies-to:
  - HTTP API Ports of .NET products
tags:
  - dotnet
  - aspnet-core
  - minimal-apis
  - http
  - api-design
  - error-handling
  - security
related:
  - ARCH-001
  - CODE-001
  - SQL-001
  - API-002
  - API-003
  - API-004
  - API-005
  - API-006
---

# API-001 — .NET API Coding Standard

## 1. Purpose

Define mandatory conventions for implementing HTTP APIs using .NET and ASP.NET Core.

The standard establishes consistent approaches to API structure, HTTP semantics, contracts, validation, error handling, documentation, security, operational concerns and testing.

Authentication and authorisation, pagination, API versioning, concurrency with ETags, and idempotency keys are defined in separate, optional standards that a system adopts only when it needs them (section 8).

## 2. Scope

This standard applies to all HTTP API Ports implemented using .NET.

It applies alongside:

- ARCH-001 — .NET Product Architecture Standard
- CODE-001 — .NET Coding Standards

Where this standard defines API-specific requirements, those requirements supplement the general coding standards.

The optional standards API-002 to API-006 apply only where a system adopts them (section 8). The rules in this document apply whether or not they are adopted.

## 3. Normative language

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are used as normative requirements.

- **MUST / MUST NOT**: Mandatory requirements.
- **SHOULD / SHOULD NOT**: Expected practice unless there is a justified reason to deviate.
- **MAY**: Optional practice.

## 4. API implementation

### 4.1 Minimal APIs

1. Minimal APIs MUST be preferred over MVC controllers for new HTTP APIs.
2. Controllers MAY be used where a framework or technical requirement makes them more appropriate.
3. API endpoints MUST be organised by feature.
4. Endpoint definitions MUST remain focused on HTTP concerns.
5. Endpoint handlers MUST NOT contain business logic.
6. Where an operation has Product business rules, the endpoint MUST call the feature's Product service (ARCH-001 section 5.4), MUST call exactly one service method, and MUST NOT also change data through the `DbContext`.
7. Where an operation has no Product business rules, the endpoint MAY perform it directly with the Product's `DbContext`. The endpoint is then the unit of work and MUST save its changes once.
8. API endpoints MUST translate between HTTP contracts and Product types. A request contract MAY implement the Product's input interface for the operation directly (ARCH-001 section 5.4.2).
9. API endpoints MUST NOT directly access Product implementation details other than the feature's services, entities, input interfaces, error factories and the `DbContext`.

### 4.2 Feature organisation

1. Every API project MUST have an explicit `Features` folder.
2. Each API feature MUST have its own folder beneath `Features`, with a subfolder per use case, consistent with ARCH-001.
3. Endpoint registration MUST be grouped by feature.
4. Feature-level extension blocks MUST be used to register endpoints and compose the dependencies required by that feature.
5. Feature registration MUST remain within the API Port rather than being moved into the Product project.
6. The API MUST only expose Product features that are intentionally made available through that Port.
7. Shared API infrastructure MAY be placed outside feature folders where it genuinely applies across multiple features. It MUST be organised by concern, for example `Infrastructure/Versioning/` or `Infrastructure/Security/`, with each concern's constants and settings in its folder.
8. Constants, settings and authorisation policies owned by a feature MUST be placed in that feature's folder (ARCH-001 section 4.4). The feature's constants classes MUST be placed in its `Constants` folder. Project-wide `Constants` or `Settings` folders MUST NOT be used.

Example:

```text
MyProduct.Api/
    Features/
        Customers/
            CustomersExtensions.cs
            Constants/
                CustomerRouteConstants.cs
                CustomerEndpointNameConstants.cs
            Create/
                CreateCustomerEndpoint.cs
                CreateCustomerRequest.cs
                CreateCustomerResponse.cs
                CreateCustomerValidator.cs
            Get/
                GetCustomerEndpoint.cs
                GetCustomerResponse.cs
        Orders/
            OrdersExtensions.cs
            Create/
                CreateOrderEndpoint.cs
                CreateOrderRequest.cs
                CreateOrderResponse.cs
                CreateOrderValidator.cs
    Program.cs
```

The feature-level extension block (for example `CustomersExtensions.cs`) sits at the feature folder level and composes all of that feature's use cases. The exact number of files per use case SHOULD reflect its complexity. Unnecessary files and abstractions MUST be avoided.

### 4.3 Dependency composition

1. API dependencies MUST be composed within the API Port.
2. Feature-level extension blocks MUST register the dependencies required by their feature.
3. Product dependencies MUST be registered without introducing dependencies from Product to the API.
4. Dependency injection MUST be used for application services and infrastructure dependencies.
5. Service locator patterns MUST NOT be used.
6. Dependencies MUST be explicit.

## 5. HTTP semantics and resource design

### 5.1 HTTP methods

Endpoints MUST use HTTP methods according to their intended semantics.

- `GET`: Retrieve resources without modifying state.
- `QUERY`: Retrieve resources using a request body to express query criteria.
- `POST`: Create resources or perform operations that are not appropriately represented by other methods.
- `PUT`: Replace a resource or its representation.
- `PATCH`: Partially modify a resource using JSON Merge Patch (section 5.6).
- `DELETE`: Delete a resource.

1. GET requests MUST NOT cause business state changes.
2. QUERY requests MUST NOT cause business state changes.
3. QUERY MUST be supported for APIs requiring complex query criteria that are unsuitable for URL query parameters.
4. QUERY MUST be treated as a read operation.
5. QUERY request bodies MUST have explicit request contracts and MUST be validated.
6. QUERY MUST NOT be used as a substitute for POST when an operation modifies state.
7. API infrastructure, routing, documentation and any applicable middleware MUST support QUERY requests.
8. API consumers and intermediaries MUST be considered when introducing QUERY because support may vary across HTTP clients, proxies and infrastructure.
9. QUERY endpoints MUST be registered with `MapMethods`, using the framework constant `HttpMethods.Query` for the method name (CODE-001 section 4.6).
10. The QUERY request body parameter MUST be marked `[FromBody]`, because Minimal APIs do not infer body binding for custom HTTP methods consistently.
11. QUERY request bodies MUST use the `application/json` media type and MUST be declared with `Accepts<T>`.
12. Where CORS is enabled, `QUERY` MUST be included in the allowed methods. QUERY is not a CORS-safelisted method, so browsers send a preflight request for it.
13. QUERY operations MUST be described in the OpenAPI document using the `query` operation defined by OpenAPI 3.2 (section 10.1).

Example:

```csharp
customers
    .MapMethods(CustomerRouteConstants.Search, [HttpMethods.Query], SearchCustomersEndpoint.HandleAsync)
    .Accepts<SearchCustomersRequest>(MediaTypeNames.Application.Json)
    .WithName(CustomerEndpointNameConstants.Search);
```

```csharp
internal static async Task<Results<Ok<SearchCustomersResponse>, ProblemHttpResult>> HandleAsync(
    [FromBody] SearchCustomersRequest request,
    SearchCustomers searchCustomers,
    HttpRequest httpRequest,
    CancellationToken cancellationToken)
```

### 5.2 Resource URLs

1. Resource-oriented URLs MUST be preferred.
2. Resource names SHOULD use plural nouns.
3. URLs MUST use consistent naming conventions.
4. Resource identifiers MUST be represented consistently.
5. URL structures SHOULD reflect meaningful resource relationships.
6. URLs MUST NOT expose internal database implementation details.
7. Verb-based routes MAY be used for operations that do not naturally represent resource manipulation.

#### 5.2.1 Resource identifiers

1. Resources MUST be identified to consumers by a GUID. Where the datastore is SQL Server, this MUST be the resource's unique external identifier (SQL-001 section 5.2).
2. Internal identifiers, such as numeric primary keys, MUST NOT appear in routes, query parameters, request or response contracts, headers or problem details.
3. Identifiers MUST be generated by the server. Consumers MUST NOT supply the identifier of a resource they are creating.
4. `PUT` MUST NOT create a resource. A `PUT` to a resource that does not exist MUST return `404 Not Found`.
5. Route parameters for identifiers MUST be named `{resourceName}Id`, for example `{customerId}`, and MUST use the `guid` route constraint, for example `{customerId:guid}`. A value that is not a GUID does not match the route and returns `404 Not Found`.
6. A resource's own identifier MUST be represented in contracts as `{resourceName}Id`, for example `customerId`. References to other resources MUST use the same name as that resource's own identifier property, for example an order's `customerId`.
7. Natural keys, such as email addresses or product codes, MUST NOT be used as resource identifiers in routes. They MAY be used as filters (section 6.5.3).
8. Identifiers MUST NOT be relied on for security, even though GUIDs are hard to guess.
9. The Product MUST use the external identifier in its inputs and outputs. Translation between external and internal identifiers MUST happen inside the Product's data access.

Example:

```text
GET    /customers
QUERY  /customers
GET    /customers/{customerId:guid}
POST   /customers
PUT    /customers/{customerId:guid}
PATCH  /customers/{customerId:guid}
DELETE /customers/{customerId:guid}
```

Where API-004 is adopted, routes also carry the API version, for example `/v1/customers`.

### 5.3 Route and endpoint-name constants

1. Each feature MUST define its route templates in a route constants class in its `Constants` folder, for example `Features/Customers/Constants/CustomerRouteConstants.cs`.
2. Each feature MUST define its endpoint names in an endpoint-name constants class in its `Constants` folder, for example `Features/Customers/Constants/CustomerEndpointNameConstants.cs`.
3. Route templates MUST NOT be duplicated as string literals across endpoint registrations.
4. Endpoint names MUST NOT be duplicated as string literals across endpoint registrations.
5. Constants MUST use descriptive names that identify the resource or operation.
6. A feature's route templates MUST be relative to its route group, and the group prefix MUST be a separate constant.
7. Each route template constant MUST be named for the operation it routes, matching the operation's endpoint-name constant, for example `Create`, `Get`, `Search`, `Update` and `Delete`. Operations that share a template MUST each have their own constant, even though the values are the same. Shared constants named for the template's shape, such as `Collection` or `ById`, MUST NOT be used, so that one operation's route can change without affecting another.
8. Route constants MUST be owned by the API Port and MUST NOT be placed in the Product project.
9. Route changes MUST be made through the relevant constants rather than scattered endpoint modifications.
10. A feature MAY reference another feature's endpoint-name constants to generate a link to that feature's resource.

Example:

```csharp
namespace MyProduct.Api.Features.Customers.Constants;

internal static class CustomerRouteConstants
{
    internal const string ApiName = "Customers";
    internal const string Group = "/customers";
    internal const string Create = "/";
    internal const string Get = "/{customerId:guid}";
    internal const string Search = "/";
    internal const string Update = "/{customerId:guid}";
    internal const string CustomerIdRouteValue = "customerId";
}

internal static class CustomerEndpointNameConstants
{
    internal const string Create = "CreateCustomer";
    internal const string Get = "GetCustomer";
    internal const string Search = "SearchCustomers";
    internal const string Update = "UpdateCustomer";
}
```

Where API-004 is adopted with URL path versioning, the version segment is defined once in the shared versioning infrastructure, not in feature route constants (API-004 section 6).

### 5.4 Status codes

1. Endpoints MUST return HTTP status codes that accurately represent the outcome.
2. Successful requests MUST use appropriate 2xx responses.
3. Invalid requests MUST use appropriate 4xx responses.
4. Unexpected server failures MUST use appropriate 5xx responses.
5. Status codes MUST NOT be used inconsistently between features.

Common responses:

| Status | Usage |
|---|---|
| 200 OK | Successful request returning a response |
| 201 Created | Resource successfully created |
| 202 Accepted | Request accepted for asynchronous processing (section 5.8) |
| 204 No Content | Successful request with no response body |
| 400 Bad Request | Malformed request or request validation failure (section 7) |
| 403 Forbidden | A Product `Error.Forbidden` (section 9.5) |
| 404 Not Found | Resource does not exist |
| 409 Conflict | Request conflicts with current resource state |
| 413 Content Too Large | Request body exceeds the configured limit (section 11.4) |
| 415 Unsupported Media Type | Request body media type is not accepted, for example a `PATCH` that is not `application/merge-patch+json` (section 5.6) |
| 422 Unprocessable Content | Well-formed, valid request rejected by a Product business rule (section 9.5) |
| 429 Too Many Requests | Caller exceeded a rate limit (section 11.4) |
| 500 Internal Server Error | Unexpected server failure |
| 504 Gateway Timeout | Request exceeded the API's request timeout (section 12.5) |

An endpoint MUST NOT return `200 OK` for an unsuccessful operation.

The optional standards add status codes where they are adopted: `401` and `403` from authentication and authorisation (API-002), `304`, `412` and `428` from conditional requests (API-005), and `409` and `422` for idempotency keys (API-006).

### 5.5 Resource creation

1. Successful resource creation SHOULD return `201 Created`.
2. The response SHOULD include a `Location` header pointing to the created resource where an appropriate retrieval endpoint exists.
3. A `Location` header, and any other link to a resource that the API returns, MUST be a relative path built with `LinkGenerator.GetPathByName` from the endpoint-name and route-value constants. It MUST NOT be an absolute URL built from the request's `Host`, so `TypedResults.CreatedAtRoute` and `TypedResults.AcceptedAtRoute` MUST NOT be used.
4. The response body SHOULD contain the created resource representation where useful.
5. Operations that create resources asynchronously MUST follow section 5.8.

The `Host` header is supplied by the caller. Host filtering (section 11.5) does not check the port, and an API behind a proxy may see an internal host name, so an absolute URL built from the request can point somewhere other than the API. API-006 also stores the `Location` header and replays it to later requests. A relative path does not depend on the request, and consumers resolve it against the URL they called (RFC 9110 section 10.2.2).

```csharp
internal static async Task<Created<CustomerResponse>> HandleAsync(
    CreateCustomerRequest request,
    CustomerService customerService,
    HttpContext httpContext,
    LinkGenerator linkGenerator,
    CancellationToken cancellationToken)
{
    var customer = await customerService.CreateAsync(request, cancellationToken);

    var location = linkGenerator.GetPathByName(
        httpContext,
        CustomerEndpointNameConstants.Get,
        new RouteValueDictionary
        {
            [CustomerRouteConstants.CustomerIdRouteValue] = customer.ExternalId,
        });

    return TypedResults.Created(location, CustomerResponse.From(customer));
}
```

### 5.6 Partial updates (PATCH)

#### 5.6.1 Format

1. `PATCH` requests MUST use JSON Merge Patch (RFC 7396) with the `application/merge-patch+json` media type.
2. JSON Patch (RFC 6902) MUST NOT be used.
3. A `PATCH` request with any other media type, including `application/json`, MUST be rejected with `415 Unsupported Media Type`.

#### 5.6.2 Semantics

1. Each property in a patch document MUST be interpreted as follows:
   - Absent: the property is left unchanged.
   - Present with a value: the property is set to that value.
   - Present with `null`: the property is cleared.
2. `null` MUST only be accepted for properties that can be cleared. `null` for a required property MUST be rejected with `400 Bad Request`.
3. Nested objects MUST be merged recursively, as defined by RFC 7396.
4. Arrays MUST be replaced in full. Where consumers need to add, change or remove individual items, those items MUST be modelled as a sub-resource with their own endpoints, for example `POST /orders/{orderId:guid}/lines`.
5. A patch document containing a property that the patch contract does not define, including read-only properties such as identifiers, MUST be rejected with `400 Bad Request`. Unknown properties MUST NOT be silently ignored.
6. `PATCH` MUST NOT create a resource. A `PATCH` to a resource that does not exist MUST return `404 Not Found`.
7. An empty patch document (`{}`) MUST NOT change the resource, and MUST return `200 OK` with the current representation.
8. A successful `PATCH` MUST return `200 OK` with the full updated representation.
9. Where API-005 is adopted, `PATCH` requests to versioned resources MUST include `If-Match`, and the response MUST include the new `ETag` (API-005 section 5.6).

#### 5.6.3 Validation and business rules

1. Patch contracts MUST be validated with FluentValidation (section 7). Rules for a property MUST apply only when that property is present in the patch document.
2. The Product MUST apply the patch and enforce its business rules against the resulting state of the resource, not only against the properties that were changed.

#### 5.6.4 Implementation

1. Each `PATCH` endpoint MUST have its own patch request contract. The contract for the full resource MUST NOT be reused for `PATCH`.
2. Patch contracts MUST distinguish an absent property from a property set to `null`. The Product MUST define an `Optional<T>` type for this purpose, and the API Port MUST provide the JSON converter for it, registered in the central serialisation configuration (section 6.4).
3. Patch contracts MUST reject unknown properties. This is provided by the central serialiser configuration (section 6.4.7).
4. `PATCH` endpoints MUST declare the `application/merge-patch+json` media type using `Accepts<T>`, so that it is enforced and documented in the OpenAPI document.
5. The OpenAPI document MUST identify which properties can be cleared with `null`.

Example patch request:

```text
PATCH /customers/7f1c2e9a-3b4d-4e5f-8a6b-1c2d3e4f5a6b
Content-Type: application/merge-patch+json

{
  "name": "Ada King",
  "phoneNumber": null
}
```

This sets `name`, clears `phoneNumber` and leaves every other property unchanged.

Example patch contract and validator:

```csharp
public sealed record UpdateCustomerRequest(
    Optional<string> Name,
    Optional<string?> PhoneNumber);

internal sealed class UpdateCustomerRequestValidator : AbstractValidator<UpdateCustomerRequest>
{
    public UpdateCustomerRequestValidator()
    {
        RuleFor(request => request.Name.Value)
            .NotEmpty()
            .MaximumLength(200)
            .When(request => request.Name.HasValue);

        RuleFor(request => request.PhoneNumber.Value)
            .MaximumLength(30)
            .When(request => request.PhoneNumber.HasValue);
    }
}
```

`Name` cannot be cleared, so `"name": null` fails the `NotEmpty` rule and returns `400`. `PhoneNumber` can be cleared, so `"phoneNumber": null` is accepted.

Example endpoint registration:

```csharp
customers
    .MapPatch(CustomerRouteConstants.Update, UpdateCustomerEndpoint.HandleAsync)
    .Accepts<UpdateCustomerRequest>(JsonMediaTypeConstants.MergePatchJson)
    .WithName(CustomerEndpointNameConstants.Update);
```

### 5.7 Idempotency and retries

The `Idempotency-Key` header for `POST` requests is defined in API-006 and applies only where a system adopts it (section 8).

#### 5.7.1 Idempotent methods

1. `GET`, `QUERY`, `PUT` and `DELETE` MUST be implemented so that repeating a request has the same effect on the resource as sending it once.
2. Where API-005 is adopted, retries of `PUT`, `PATCH`, `DELETE` and state-changing `POST` requests to existing versioned resources are also protected by `If-Match` (API-005 section 5.6).

#### 5.7.2 Retrying POST requests

1. `POST` requests are not idempotent. Where consumers must be able to retry `POST` requests safely, the system MUST adopt API-006, which defines the `Idempotency-Key` header.

### 5.8 Long-running operations

#### 5.8.1 When to use

1. An operation that cannot reliably complete within 5 seconds MUST be implemented as a long-running operation.
2. A long-running operation MUST return `202 Accepted` and MUST NOT hold the request open until the work completes.
3. The request MUST be validated before `202 Accepted` is returned. Request validation failures MUST return `400 Bad Request`, and business rules that can be checked immediately MUST be checked and return the appropriate error (section 9.5). `202 Accepted` means the request has been accepted for processing, not that it will succeed.

#### 5.8.2 Accepted response

1. The `202 Accepted` response MUST include:
   - A `Location` header containing the relative path of the operation status resource (section 5.5).
   - A `Retry-After` header containing the recommended number of seconds before the consumer polls the operation.
   - A body containing the operation status representation (section 5.8.3).
2. Where API-006 is adopted, long-running operations that are started with `POST` MUST support `Idempotency-Key`, and a replayed request MUST return the original `202 Accepted` response without starting a second operation (API-006 section 4).

#### 5.8.3 Operation status resource

1. Operation status MUST be exposed at `GET /operations/{operationId:guid}`, carrying the API version where API-004 is adopted, with its routes defined in the operations feature's route constants (section 5.3).
2. `operationId` MUST be a GUID. It MUST NOT be an internal identifier.
3. The operation status representation MUST contain:

| Property | Description |
|---|---|
| `operationId` | The operation identifier |
| `status` | One of `notStarted`, `running`, `succeeded`, `failed` or `cancelled` |
| `createdAt` | When the operation was accepted |
| `lastUpdatedAt` | When the status last changed |
| `resultLocation` | When `status` is `succeeded` and the operation produced a resource, the relative path of that resource (section 5.5); otherwise `null` |
| `error` | When `status` is `failed`, a problem details object (section 9.6) describing the failure; otherwise `null` |

4. `GET` on the operation status resource MUST return `200 OK` in every status. It MUST NOT redirect to the result.
5. While the status is `notStarted` or `running`, the response MUST include `Retry-After`.
6. `succeeded`, `failed` and `cancelled` are final. A status MUST NOT change once it is final.
7. When the operation fails because of a Product error, `error` MUST be produced by the shared Product error mapping (section 9.5), including its `status` and `code`.
8. Where API-002 is adopted, an operation MUST only be visible to the caller who started it, and other callers MUST receive `404 Not Found` (API-002 section 7).
9. Operation status MUST be retained for at least 24 hours after the operation reaches a final status. The retention period MUST be documented. After it, the operation MUST return `404 Not Found`.

#### 5.8.4 Cancellation

1. Operations MAY support cancellation with `POST /operations/{operationId:guid}/cancel`.
2. Where cancellation is supported, a successful cancellation request MUST return `202 Accepted`. The status changes to `cancelled` when the work has stopped.
3. A cancellation request for an operation in a final status MUST return `409 Conflict`.
4. Whether an operation can be cancelled MUST be documented.

#### 5.8.5 Implementation

1. Accepted work MUST be recorded durably before `202 Accepted` is returned, so that it survives a restart of the API.
2. The API MUST NOT perform accepted work in its own process, for example with `Task.Run`, fire-and-forget tasks or in-memory queues.
3. The API Port MUST record the operation and publish the work to a durable queue. The operation record and the queued work SHOULD be written atomically, for example with a transactional outbox.
4. The work MUST be performed by a Worker Port (ARCH-001), which invokes the Product feature and updates the operation status from its result.
5. The Product feature that performs the work MUST NOT depend on the operation status mechanism.
6. Operation status storage MUST be shared by the API Port and the Worker Port, and MUST be implemented once as shared infrastructure.
7. Callbacks or webhooks MAY be offered in addition to the operation status resource, but MUST NOT replace it.
8. The OpenAPI document MUST describe the `202 Accepted` response, its headers and the operation status representation for each long-running operation.

Example:

```text
POST /customer-imports
202 Accepted
Location: /operations/3c9d2f7e-6a1b-4c8d-9e0f-1a2b3c4d5e6f
Retry-After: 5
```

```json
{
  "operationId": "3c9d2f7e-6a1b-4c8d-9e0f-1a2b3c4d5e6f",
  "status": "notStarted",
  "createdAt": "2026-12-08T14:30:00Z",
  "lastUpdatedAt": "2026-12-08T14:30:00Z",
  "resultLocation": null,
  "error": null
}
```

```text
GET /operations/3c9d2f7e-6a1b-4c8d-9e0f-1a2b3c4d5e6f
200 OK
```

```json
{
  "operationId": "3c9d2f7e-6a1b-4c8d-9e0f-1a2b3c4d5e6f",
  "status": "succeeded",
  "createdAt": "2026-12-08T14:30:00Z",
  "lastUpdatedAt": "2026-12-08T14:31:12Z",
  "resultLocation": "/customer-imports/9a8b7c6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
  "error": null
}
```

## 6. Request and response contracts

### 6.1 API contracts

1. Request and response contracts MUST be explicitly defined.
2. API contracts MUST be independent of EF Core entity types.
3. EF Core entities MUST NOT be returned directly from endpoints.
4. Internal Product implementation types MUST NOT be exposed directly unless they are intentionally designed as public contracts.
5. Request and response contracts SHOULD be feature-specific.
6. API contracts SHOULD remain stable independently of internal Product implementation changes.
7. Unnecessary mapping frameworks and abstraction layers MUST be avoided.

### 6.2 Request handling

1. Request bodies MUST be deserialised into explicit request contracts.
2. Query parameters, route parameters and headers MUST be used according to their intended purpose.
3. Request models MUST distinguish required and optional values.
4. Input MUST be validated before Product functionality is invoked.
5. API boundary validation MUST NOT replace business rule enforcement within Product features.

### 6.3 Response handling

1. Response bodies MUST represent the requested resource or operation result.
2. APIs MUST NOT impose a universal success response envelope. The collection contract defined in section 6.5.1 is a resource representation, not an envelope, and MUST be used for collection responses.
3. Normal HTTP response bodies SHOULD be used.
4. Response contracts MUST NOT expose sensitive information or internal implementation details.
5. Empty responses SHOULD use `204 No Content` where appropriate.
6. Consumers MUST be told, in the API documentation, to ignore unknown response properties, so that properties can be added to response contracts.

### 6.4 JSON serialisation

#### 6.4.1 General

1. JSON MUST be the default API representation unless another format is explicitly required.
2. JSON MUST be encoded as UTF-8.
3. `System.Text.Json` MUST be used. `Newtonsoft.Json` MUST NOT be used.
4. Serialisation MUST be configured once, centrally, using `ConfigureHttpJsonOptions`. Features MUST NOT apply their own serialiser options.
5. Deserialisation failures MUST return `400 Bad Request` as problem details (section 9.6). The response MUST identify the JSON path of the failure where possible and MUST NOT expose .NET type names or exception messages.

#### 6.4.2 Property names

1. Property names MUST be camelCase, for example `customerId`, `createdAt`, `websiteUrl`.
2. C# property names MUST follow .NET naming conventions, so that camelCase conversion produces consistent names. Acronyms of three or more letters MUST be written as words, for example `Url` and `Http`, not `URL` and `HTTP`; `Id` MUST be written as `Id`, not `ID`.
3. Property name matching on requests MUST be case-sensitive.
4. Requests containing properties that the request contract does not define MUST be rejected with `400 Bad Request`.

#### 6.4.3 Required, optional and null values

1. Required request properties MUST be declared with the C# `required` modifier or as required constructor parameters. A request that omits a required property MUST be rejected with `400 Bad Request`.
2. Nullable reference type annotations MUST be enforced during deserialisation, so that `null` for a non-nullable property is rejected with `400 Bad Request`.
3. Response properties MUST always be present. A property with no value MUST be serialised as `null` and MUST NOT be omitted.
4. Collection properties MUST be serialised as an empty array when they have no items, never as `null`.
5. `null` in `PATCH` requests has the meaning defined in section 5.6.

#### 6.4.4 Fixed sets of values

1. Contracts MUST NOT declare enum properties (CODE-001 section 4.2). A property whose value comes from a fixed set MUST be typed as an enumeration class or a closed hierarchy. Conversion between it and the Product's type MUST be written once, as implicit conversion operators or a mapper.
2. Values MUST be serialised as camelCase strings, for example `active` and `onHold`, by a `JsonConverter` for the type that is registered in the central serialiser configuration (section 6.4.7).
3. Values MUST NOT be serialised or accepted as integers. A request containing a value that is not in the set MUST be rejected with `400 Bad Request`: the converter throws `JsonException`, which is handled like any other malformed JSON.
4. The API documentation MUST tell consumers to tolerate values they do not recognise in responses, because new values may be added without a breaking change.
5. Every fixed set and its values MUST be described in the OpenAPI document as a string schema whose `enum` keyword lists the values, using a schema transformer.

#### 6.4.5 Dates and times

1. Points in time MUST use `DateTimeOffset` in contracts and MUST be serialised in ISO 8601 format in UTC with a `Z` suffix, for example `2026-12-08T14:30:00Z`.
2. `DateTime` MUST NOT be used in contracts.
3. Requests MAY supply points in time with any UTC offset. The API MUST convert them to UTC before passing them to the Product.
4. Dates without a time MUST use `DateOnly` and be serialised as `yyyy-MM-dd`, for example `2026-12-08`.
5. Times of day without a date MUST use `TimeOnly` and be serialised as `HH:mm:ss`.
6. Durations SHOULD be represented as integers with the unit in the property name, for example `timeoutSeconds`. `TimeSpan` SHOULD NOT be used in contracts.
7. Date and time property names SHOULD use the suffix `At` for points in time, for example `createdAt`, and `On` for dates, for example `dueOn`.

#### 6.4.6 Numbers and identifiers

1. Numbers MUST be serialised and accepted as JSON numbers. Numbers supplied as JSON strings MUST be rejected with `400 Bad Request`.
2. Integer values that can exceed 2^53 MUST be serialised as strings, because many JSON consumers cannot represent them exactly.
3. Monetary amounts MUST be represented as an object with an `amount` (a JSON number, from a C# `decimal`) and a `currency` (an ISO 4217 code), for example `{ "amount": 19.99, "currency": "GBP" }`.
4. GUIDs MUST be serialised as lowercase, hyphenated strings, for example `7f1c2e9a-3b4d-4e5f-8a6b-1c2d3e4f5a6b`.

#### 6.4.7 Configuration

The rules above MUST be applied through the central serialiser configuration:

```csharp
builder.Services.ConfigureHttpJsonOptions(options =>
{
    var serializerOptions = options.SerializerOptions;

    serializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
    serializerOptions.PropertyNameCaseInsensitive = false;
    serializerOptions.UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow;
    serializerOptions.RespectNullableAnnotations = true;
    serializerOptions.RespectRequiredConstructorParameters = true;
    serializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.Never;
    serializerOptions.NumberHandling = JsonNumberHandling.Strict;
    serializerOptions.Converters.Add(new UtcDateTimeOffsetJsonConverter());
    serializerOptions.Converters.Add(new CustomerStatusJsonConverter());
    serializerOptions.Converters.Add(new OptionalJsonConverterFactory());
});
```

`ConfigureHttpJsonOptions` starts from the ASP.NET Core web defaults, which accept numbers as strings and match property names case-insensitively. Both MUST be overridden as shown.

### 6.5 Collections

#### 6.5.1 Collection contract

1. Collection responses MUST be a JSON object with an `items` property containing an array of the resources.
2. Collection responses MUST NOT be returned as a top-level JSON array, because a top-level array cannot be extended without a breaking change.
3. An empty collection MUST return `200 OK` with an empty `items` array, not `404 Not Found` or `204 No Content`.
4. Where API-003 is adopted, every collection endpoint MUST be paginated and the contract gains the paging properties defined there.

Example:

```text
GET /customers?status=active&sort=name
```

```json
{
  "items": [
    { "customerId": "7f1c2e9a-3b4d-4e5f-8a6b-1c2d3e4f5a6b", "name": "Ada Lovelace", "status": "active" }
  ]
}
```

#### 6.5.2 Sorting

1. Sorting MUST be requested with the `sort` parameter as a comma-separated list of property names. A `-` prefix indicates descending order, for example `sort=name,-createdAt`.
2. Each collection endpoint MUST define the properties that can be sorted on. A request that sorts on any other property MUST be rejected with `400 Bad Request`.
3. Sortable properties MUST be supported by appropriate indexes (SQL-001).
4. Each collection endpoint MUST define a default sort order, used when `sort` is not supplied.

#### 6.5.3 Filtering

1. Simple filters MUST be expressed as query parameters named after the response property they filter on, for example `status=active`.
2. Each collection endpoint MUST define the filters it supports. Filter values MUST be validated with FluentValidation (section 7).
3. Range filters MUST use the property name with a `From` or `To` suffix, for example `createdFrom` and `createdTo`. `From` is inclusive and `To` is exclusive.
4. Filters that are too complex for query parameters MUST use QUERY (section 5.1). QUERY requests MUST carry `sort` in the request body alongside the criteria, and MUST return the same collection contract.

## 7. Validation

### 7.1 FluentValidation

1. FluentValidation MUST be used for API request validation.
2. Validators MUST be implemented using `AbstractValidator<T>`.
3. Validators MUST be registered through dependency injection.
4. Validation MUST be executed through ASP.NET Core Minimal API endpoint filters.
5. Validation MUST occur before the endpoint handler invokes Product functionality.
6. Validators MUST be associated with the relevant feature and request contract.
7. Validation logic MUST NOT be duplicated in endpoint handlers.
8. Validators MUST NOT contain business operations or access persistence directly.
9. Validation rules MUST provide meaningful error messages.
10. Asynchronous validation rules MUST be supported where required.

### 7.2 Endpoint filters

1. A reusable endpoint filter SHOULD be provided to execute FluentValidation validators.
2. The filter MUST resolve the appropriate validator from dependency injection.
3. The filter MUST validate the request before allowing endpoint execution.
4. Validation failures MUST prevent the endpoint handler from executing.
5. Validation failures MUST produce a consistent `400 Bad Request` response using `ProblemDetails` or `ValidationProblemDetails`.
6. Validation errors SHOULD identify the relevant request properties.
7. Filters MUST NOT perform Product business validation.

### 7.3 Validation responsibilities

Validation MUST be separated according to responsibility:

- API validation: Request structure, required fields, formats, lengths, ranges and other request-boundary constraints.
- Product validation: Business rules, domain invariants, state transitions and business constraints.

Passing API validation MUST NOT imply that a business operation is valid.

## 8. Optional standards

Some API capabilities are needed by only some systems. Each is defined in its own standard, which applies only where a system adopts it.

| ID | Standard | Adopt when |
|---|---|---|
| API-002 | [HTTP API Authentication and Authorisation Standard](api-authentication-standard.md) | Callers must be identified, or access must be restricted |
| API-003 | [HTTP API Pagination Standard](api-pagination-standard.md) | Collection endpoints must return results one page at a time |
| API-004 | [HTTP API Versioning Standard](api-versioning-standard.md) | The API is published to consumers whose upgrades the team does not control |
| API-005 | [HTTP API Concurrency and ETag Standard](api-etag-standard.md) | Consumers update datastore-backed resources that other callers may change concurrently |
| API-006 | [HTTP API Idempotency Key Standard](api-idempotency-standard.md) | Consumers must be able to retry `POST` requests without applying a change twice |

1. The optional standards a system adopts MUST be recorded in the system's architecture documentation, for example its README or an ADR.
2. Once adopted, every rule in an optional standard is mandatory for the system's HTTP API Ports.
3. An optional standard MUST be adopted for the whole API Port, not for individual features or endpoints.
4. Where an optional standard is not adopted, its rules MUST NOT be partially implemented. A system that needs part of an optional standard MUST adopt all of it, or record the deviation in an ADR.
5. Rules in this document that depend on an optional standard state so, and apply only where that standard is adopted.

## 9. Error handling and capture

### 9.1 Centralised error capture

1. Centralised error capture MUST be implemented for every API.
2. Unhandled exceptions MUST be captured centrally through ASP.NET Core exception-handling middleware or an equivalent central mechanism.
3. Unexpected failures MUST be logged centrally with appropriate diagnostic context.
4. Exceptions MUST NOT be silently swallowed.
5. Error capture MUST include sufficient information to investigate failures, including the trace identifier (CODE-001 section 4.11).
6. Sensitive information MUST NOT be exposed in logs or returned to callers.
7. Errors MUST NOT be captured and logged repeatedly at multiple layers without a clear diagnostic purpose.
8. Cancellation MUST be distinguished from unexpected application failures.
9. Centralised error handling MUST translate exceptions into appropriate HTTP responses.

### 9.2 Error responses

1. `ProblemDetails` MUST be used for API error responses.
2. `ValidationProblemDetails` SHOULD be used for request validation failures.
3. Error response structures MUST be consistent across features.
4. Error responses MUST NOT expose stack traces, internal exception details, secrets or implementation information.
5. Appropriate HTTP status codes MUST accompany error responses.
6. Error responses SHOULD contain sufficient information for callers to understand and correct the problem.

### 9.3 Exception handling

1. Expected business failures MUST be represented explicitly as Product errors (ARCH-001 section 5.5) rather than relying on exceptions for normal control flow.
2. Unexpected exceptions MUST be logged.
3. Exceptions MUST NOT be returned directly to API consumers.
4. Cancellation MUST NOT be treated as an unexpected server failure.
5. Error handling MUST preserve appropriate HTTP semantics.
6. Feature-specific error translation MAY be implemented where required by the feature's contract, while centralised capture and response handling remain in place.
7. Status codes, headers and bodies received from external services MUST NOT be returned to API callers. Failures of external services MUST be translated as defined in CODE-001 section 4.12.3.

### 9.4 Consistency

Common error handling behaviour MUST be implemented centrally rather than duplicated across endpoint handlers.

Feature-specific error translation MAY be implemented where required by the feature's contract.

### 9.5 Product error mapping

The Product's result and error types, and the error kinds, are defined in ARCH-001 section 5.5. This section defines how the API maps them to HTTP.

#### 9.5.1 Product errors

1. Error codes MUST be returned to API callers in the `code` member of problem details (section 9.6).
2. Changing or removing an error code is a breaking change to the API (ARCH-001 section 5.5.1; API-004 section 5 where adopted).

#### 9.5.2 Error kinds and status codes

The API MUST map Product error kinds to HTTP status codes as follows:

| Error kind | Status |
|---|---|
| `Error.NotFound` | 404 Not Found |
| `Error.Conflict` | 409 Conflict |
| `Error.VersionMismatch` | 409 Conflict; where API-005 is adopted, 412 Precondition Failed when the version was supplied in `If-Match` (API-005 section 5.5) |
| `Error.RuleViolation` | 422 Unprocessable Content |
| `Error.Forbidden` | 403 Forbidden |

1. Request validation failures detected by the API (section 7) MUST return 400 Bad Request. Business rule violations reported by the Product MUST return 422 Unprocessable Content. 400 MUST NOT be used for business rule violations, and 422 MUST NOT be used for request validation failures.
2. Responses produced by framework middleware, such as authentication and authorisation (API-002), are not Product errors and MUST NOT be routed through this mapping.
3. When an error kind is added to ARCH-001 section 5.5.2, this table MUST be updated in the same change.
4. Unexpected exceptions MUST be handled by centralised error capture (section 9.1) and return 500 Internal Server Error.
5. Request cancellation MUST NOT be mapped to an error response or logged as an error.

#### 9.5.3 Implementation

1. The mapping from Product errors to HTTP responses MUST be implemented once, in the API Port, as shared API infrastructure.
2. Endpoint handlers MUST use the shared mapping and MUST NOT translate error kinds to status codes themselves.
3. The shared mapping and endpoint handlers MUST use `switch` expressions without discard (`_`) or `var` arms (ARCH-001 section 5.5.3), so that a new error kind or result case fails the build until it is mapped.
4. Feature-specific translation MAY override the shared mapping only where the feature's contract requires it (section 9.3), and the override MUST be documented in the OpenAPI document.
5. Endpoint handlers MUST return `TypedResults` and MUST declare every status code they can return, including error status codes, so that the OpenAPI document is accurate.

Example of the shared mapping in the API Port:

```csharp
namespace MyProduct.Api.Errors;

public static class ErrorExtensions
{
    extension(Error error)
    {
        public ProblemHttpResult ToProblem(HttpRequest request) => TypedResults.Problem(
            statusCode: error switch
            {
                Error.NotFound => StatusCodes.Status404NotFound,
                Error.Conflict => StatusCodes.Status409Conflict,
                Error.VersionMismatch => StatusCodes.Status409Conflict,
                Error.RuleViolation => StatusCodes.Status422UnprocessableEntity,
                Error.Forbidden => StatusCodes.Status403Forbidden
            },
            detail: error.Message,
            extensions: new Dictionary<string, object?>
            {
                [ProblemDetailsConstants.Code] = error.Code
            });
    }
}
```

Where API-005 is adopted, the `Error.VersionMismatch` arm is replaced as shown in API-005 section 5.5.

Example of an endpoint handler that calls a feature service:

```csharp
private static async Task<Results<Ok<UpdateCustomerResponse>, ProblemHttpResult>> HandleAsync(
    Guid customerId,
    UpdateCustomerRequest request,
    CustomerService customerService,
    CancellationToken cancellationToken)
{
    var customerResult = await customerService.UpdateAsync(customerId, request, cancellationToken);

    return customerResult switch
    {
        Customer customer => TypedResults.Ok(UpdateCustomerResponse.From(customer)),
        Error error => error.ToProblem()
    };
}
```

An endpoint that performs an operation directly (section 4.1) reports a failure with the feature's error factory, for example `CustomerErrors.NotFound(customerId).ToProblem()`, so that it is mapped in the same way.

### 9.6 Problem details format

1. Every error response MUST use the `application/problem+json` media type.
2. This includes responses generated by the framework, such as unmatched routes (404), unsupported methods (405), unsupported media types (415) and authentication or authorisation failures (401, 403). `AddProblemDetails`, `UseExceptionHandler` and `UseStatusCodePages` MUST be configured to achieve this.
3. Problem details MUST include `status` and `title`, and SHOULD include `detail` where it helps the caller correct the problem.
4. Responses produced from Product errors MUST include the Product error code in a `code` extension member.
5. Every problem details response MUST include a `traceId` extension member containing the current trace identifier, so that callers can reference it when reporting problems.
6. Request validation failures MUST use `ValidationProblemDetails`, with an `errors` member keyed by request property name.
7. The `type` member MAY be omitted. Where it is used, it MUST be a stable URI that resolves to documentation describing the problem.
8. Problem details MUST NOT include stack traces, exception messages from unexpected failures, or other internal details (section 9.2).

Example:

```json
{
  "status": 422,
  "title": "Unprocessable Content",
  "detail": "A customer with this email address is already registered.",
  "code": "customers.email-already-registered",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

## 10. API documentation

### 10.1 OpenAPI

1. OpenAPI documentation MUST be generated for the API.
2. The OpenAPI document MUST use OpenAPI 3.2, because earlier versions cannot describe the QUERY method.
3. Every externally accessible endpoint MUST be represented in the OpenAPI document.
4. Endpoints MUST have meaningful operation summaries.
5. Descriptions SHOULD explain important request constraints and behaviour.
6. Response status codes and response contracts MUST be documented.
7. Request parameters and request bodies MUST be documented.
8. QUERY operations MUST be documented as OpenAPI 3.2 `query` operations, including their request body.
9. Where the OpenAPI generator in use cannot produce OpenAPI 3.2 or `query` operations, a document transformer MUST add them. The generator MUST NOT be allowed to omit QUERY operations or describe them as another method.
10. OpenAPI configuration SHOULD be centralised.
11. Where API-002 is adopted, the OpenAPI document MUST describe authentication requirements (API-002 section 8). Where API-004 is adopted, each published version MUST have its own OpenAPI document (API-004 section 7).

### 10.2 Contract changes

1. Changes to a published API MUST NOT break existing consumers without notice.
2. Where API-004 is adopted, breaking changes are defined, versioned, deprecated and retired as it requires.

## 11. Security

### 11.1 Authentication and authorisation

1. Authentication and authorisation of callers are defined in API-002.
2. Where API-002 is not adopted, the API MUST NOT be exposed to callers outside the trust boundary it is deployed in, and that boundary MUST be recorded in the system's architecture documentation.

### 11.2 Resource-level authorisation

1. Whether a caller may act on a particular resource is a business rule, enforced by the Product and reported as an `Error.Forbidden` Product error (section 9.5), whether or not API-002 is adopted.

### 11.3 Input and output security

1. All external input MUST be treated as untrusted.
2. Input MUST be validated and constrained appropriately.
3. Sensitive information MUST NOT be returned unless explicitly required and authorised.
4. Secrets MUST NOT be stored in source code.
5. Sensitive request and response data MUST NOT be logged unnecessarily.

### 11.4 Request limits

1. The maximum request body size MUST be set explicitly for the API, and SHOULD NOT exceed 1 MB unless an endpoint requires more. Endpoints that require more MUST set their own limit. Requests over the limit return `413 Content Too Large`.
2. Rate limiting MUST be applied using the ASP.NET Core rate limiting middleware, with limits supplied through configuration. Where API-002 is adopted, limits MUST be partitioned by authenticated caller; otherwise the partition key MUST be documented.
3. Rejected requests MUST return `429 Too Many Requests` with a `Retry-After` header. The middleware's default rejection status code is `503` and MUST be changed.
4. Where the API runs as more than one instance, rate limits MUST be documented as applying per instance, unless a shared rate limiting store is used.
5. Where limits are partitioned by client IP address:
   - IPv4 clients MUST be partitioned by address.
   - IPv6 clients MUST be partitioned by their /64 network, not by full address, because a client is usually assigned a whole /64 and can send each request from a different address in it.
   - IPv4-mapped IPv6 addresses (`::ffff:a.b.c.d`) MUST be converted to IPv4 before partitioning, because dual-mode sockets report IPv4 clients this way and all such addresses fall in one /64.
   - The client address MUST be the one established by the forwarded headers configuration (section 11.5), never a forwarded header read directly.

### 11.5 Transport and response headers

1. APIs MUST only be served over HTTPS in deployed environments. TLS MAY be terminated by a load balancer or gateway in front of the API.
2. HTTP requests MUST NOT be redirected to HTTPS. `UseHttpsRedirection` MUST NOT be used, because a redirect happens after the client has already sent its credentials over HTTP. The API MUST NOT listen on HTTP, or MUST reject HTTP requests.
3. `UseHsts` MUST be enabled outside development, with a `max-age` of at least one year.
4. Where the API runs behind a proxy or load balancer, the forwarded headers middleware MUST be configured, and MUST trust only the known proxies or networks.
5. `AllowedHosts` MUST list the host names the API is reached by, and MUST NOT be `*` in any configuration file or deployed environment. The default in `appsettings.json` MUST be `localhost`, so that an environment that does not set its host names rejects requests rather than accepting any `Host`. Links that the API returns are relative paths (section 5.5) and do not use the request's `Host`. Health probes MUST send an allowed host name.
6. Every response MUST include:
   - `X-Content-Type-Options: nosniff`
   - `X-Frame-Options: DENY`
   - `Content-Security-Policy: frame-ancestors 'none'`
7. Responses that contain personal or sensitive data MUST include `Cache-Control: no-store`. Other responses to authenticated requests MUST include `Cache-Control: private, no-cache`, so that they are not stored by shared caches. Where API-005 is adopted, they are revalidated with ETags (API-005 section 5.3).
8. The `Server` response header MUST be removed, by setting Kestrel's `AddServerHeader` option to `false`.

### 11.6 CORS

1. CORS MUST be configured explicitly where cross-origin access is required.
2. Allowed origins SHOULD be restricted to known consumers.
3. Wildcard origins MUST NOT be used with credentials.
4. CORS MUST NOT be treated as an authentication or authorisation mechanism.

### 11.7 OpenAPI exposure

1. The OpenAPI document MAY be served in every environment, so that consumers can obtain it.
2. Where API-002 is adopted and the API is not public, the OpenAPI document endpoint MUST require authentication (API-002 section 8).
3. Interactive API explorers, such as Swagger UI or Scalar, MUST NOT be served in production.

## 12. Operational concerns

### 12.1 Observability

APIs MUST follow the observability requirements in CODE-001 section 4.11. The following requirements are specific to APIs.

1. APIs MUST accept the W3C `traceparent` and `tracestate` headers from callers, and MUST propagate trace context on outgoing HTTP requests.
2. The trace identifier MUST be returned to callers in problem details responses (section 9.6).
3. Where CORS is enabled, `traceparent` and `tracestate` MUST be included in the allowed request headers.
4. Requests MUST NOT be logged individually at `Information` or above. The ASP.NET Core trace and metrics for each request provide this information.
5. The ASP.NET Core HTTP logging middleware MUST NOT be configured to record request or response bodies.
6. Responses with `4xx` status codes MUST NOT be logged at `Error` or `Critical`. Responses with `5xx` status codes MUST be logged at `Error` by centralised error capture (section 9.1).
7. Health check requests SHOULD be excluded from tracing.
8. Long-running operations (section 5.8) MUST carry the trace context of the accepting request to the Worker Port.

### 12.2 Cancellation

1. Endpoint handlers MUST accept a `CancellationToken` where appropriate.
2. Cancellation tokens MUST be propagated to asynchronous Product operations and external dependencies.
3. Request cancellation MUST be handled without generating unnecessary error responses or misleading error logs.

### 12.3 Health checks

1. APIs SHOULD expose health check endpoints.
2. Liveness and readiness checks SHOULD be distinguished where deployment requirements warrant it.
3. Health endpoints MUST NOT disclose sensitive infrastructure or configuration details.
4. Readiness checks SHOULD reflect dependencies necessary for the API to serve requests.

### 12.4 Configuration

1. Environment-specific configuration MUST be externalised.
2. Secrets MUST be obtained through appropriate secret-management mechanisms.
3. Configuration MUST be validated at application startup where practical.
4. Configuration values MUST NOT be hard-coded into endpoint implementations.

### 12.5 Request timeouts

1. Request timeouts MUST be applied with the ASP.NET Core request timeouts middleware (`AddRequestTimeouts` and `UseRequestTimeouts`).
2. A default request timeout policy MUST be configured. The default SHOULD be 10 seconds, so that operations expected to complete within 5 seconds (section 5.8) have a margin.
3. Endpoints MAY use a named policy with a different timeout. Named policies MUST be defined centrally, with names defined in constants.
4. A request that exceeds its timeout MUST return `504 Gateway Timeout` as problem details.
5. A timeout MUST be logged at `Warning`, and MUST be distinguished from cancellation by the caller, which is not logged as a failure (section 12.2).
6. The total timeout of outbound calls made while handling a request MUST be shorter than the request timeout (CODE-001 section 4.12.2).
7. `HostOptions.ShutdownTimeout` MUST be longer than the longest request timeout (CODE-001 section 4.13.2).

### 12.6 Output caching

1. Where API-005 is adopted, ETags and conditional requests are the primary caching mechanism (API-005 section 5.3).
2. Output caching MAY be used only for responses that are identical for every caller, such as public reference data.
3. Output caching MUST NOT be used for responses that vary by caller or contain personal or sensitive data.
4. Cached responses MUST be evicted, using cache tags, when the data they contain changes.
5. Where the API runs as more than one instance, output caching MUST use a shared store, such as Redis, so that every instance evicts the same entries.

## 13. API testing

API testing follows the test categories defined in ARCH-001:

- Unit tests verify individual units of Product behaviour without external infrastructure.
- Integration tests exercise Product behaviour with external dependencies mocked. They MUST NOT test HTTP or other transport-specific behaviour.
- Acceptance tests exercise the API through HTTP using real dependencies provided by Testcontainers. They MUST NOT mock external dependencies.

Test tools are defined in CODE-001 section 4.9.1.

The requirements below apply to acceptance tests of the API Port.

- Acceptance tests MUST host the API in-process with `WebApplicationFactory<Program>`. Dependencies MUST be provided by Testcontainers and supplied to the API through configuration overrides.
1. API behaviour MUST be tested through HTTP endpoints in the AcceptanceTests project.
2. Tests MUST verify observable HTTP behaviour rather than private endpoint implementation details.
3. Tests MUST verify appropriate status codes, headers and response contracts.
4. Validation tests MUST confirm that invalid requests are rejected before Product functionality executes.
5. Centralised error capture and exception translation MUST be tested.
6. QUERY requests MUST be tested, including request-body validation.
7. Acceptance tests MUST host the real API and SHOULD use Testcontainers to provide real dependencies such as databases and message brokers.
8. Acceptance tests MUST exercise the externally observable API behaviour.
9. Test coverage MUST include successful and unsuccessful request scenarios.
10. API tests MUST follow CODE-001 naming and visibility requirements.
11. Each Product error kind an endpoint can return MUST be tested for the correct status code and `code` extension member.
12. Tests MUST confirm that framework-generated errors, such as unmatched routes and unsupported methods, return problem details.
13. Collection endpoints MUST be tested, including:
   - An empty collection returns `200 OK` with an empty `items` array.
   - Sorting on a property that is not allowed returns `400`.
   - A filter value that fails validation returns `400`.
14. `PATCH` MUST be tested for every patchable resource, including:
   - A property that is absent is left unchanged.
   - A clearable property set to `null` is cleared, and a required property set to `null` returns `400`.
   - An unknown or read-only property returns `400`.
   - A request with `application/json` or any other media type returns `415`.
   - A `PATCH` to a resource that does not exist returns `404`.
15. JSON handling MUST be tested, including:
   - An unknown property, a missing required property, or `null` for a non-nullable property returns `400`.
   - A number supplied as a string, or a value from a fixed set supplied as an integer or as a value outside the set, returns `400`.
   - The `400` response for malformed JSON does not expose .NET type names or exception messages.
   - Points in time in responses are in UTC with a `Z` suffix.
16. Long-running operations MUST be tested, including:
   - The `202 Accepted` response includes `Location`, `Retry-After` and the operation status representation.
   - The operation reaches `succeeded` with the correct `resultLocation`, and `failed` with an `error` produced by the Product error mapping.
   - Accepted work completes after the API is restarted before the work is processed.
   - Cancellation behaves as documented, and cancelling an operation in a final status returns `409`.
17. Each adopted optional standard (section 8) MUST be tested as that standard requires.
18. Request limits and host filtering MUST be tested, including:
   - A client that exceeds its rate limit receives `429` with `Retry-After`.
   - Where limits are partitioned by client IP address: two IPv4 addresses have separate limits; an IPv4 address and its IPv4-mapped IPv6 form share one; two addresses in the same IPv6 /64 share one; and two /64 networks have separate limits.
   - A request whose `Host` is not allowed returns `400`.
19. Every `Location` header MUST be tested to be the exact relative path of the resource, not only to end with it.

## 14. Prohibited practices

The following are not permitted:

- Implementing business rules directly in endpoint handlers.
- Returning EF Core entities directly from endpoints.
- Returning internal implementation types as public contracts without an explicit design decision.
- Duplicating request validation logic across endpoint handlers.
- Implementing FluentValidation execution separately in individual handlers instead of using endpoint filters.
- Scattering route templates and route names as string literals throughout the API.
- Defining every feature's routes, endpoint names or policies in project-wide constants classes.
- Returning collections as a top-level JSON array.
- Using JSON Patch (RFC 6902), or accepting `PATCH` requests as `application/json`.
- Silently ignoring unknown properties in a patch document.
- Reusing the full resource contract as a patch contract.
- Creating a resource through `PATCH`.
- Using `Newtonsoft.Json`, or applying serialiser options per feature.
- Using enums in contracts, or serialising values from a fixed set as integers.
- Using `DateTime` in contracts, or returning points in time in anything other than UTC.
- Omitting response properties that have no value.
- Accepting numbers supplied as strings.
- Logging every request at `Information` or above, or recording request or response bodies.
- Logging `4xx` responses at `Error` or `Critical`.
- Returning status codes, headers or bodies from external services to API callers.
- Calling more than one Product service method from an endpoint, or changing data through the `DbContext` in an endpoint that calls a service method.
- Implementing Product business rules in an endpoint instead of calling the feature's service.
- Exposing internal identifiers, or using natural keys as route identifiers.
- Allowing consumers to supply the identifier of a resource they are creating, or creating resources through `PUT`.
- Publishing an OpenAPI document earlier than 3.2, or omitting QUERY operations from it.
- Redirecting HTTP requests to HTTPS.
- Returning `503` for rate-limited requests.
- Serving Swagger UI, Scalar or other interactive API explorers in production.
- Using output caching for responses that vary by caller or contain personal or sensitive data.
- Holding a request open until long-running work completes.
- Performing accepted work in the API process with `Task.Run`, fire-and-forget tasks or in-memory queues.
- Returning `202 Accepted` before the work has been recorded durably.
- Redirecting from the operation status resource to the result.
- Returning raw exception details to callers.
- Capturing errors inconsistently across individual endpoint handlers.
- Returning success status codes for unsuccessful operations.
- Exposing sensitive information through API responses or logs.
- Introducing a universal success response envelope without a specific requirement.
- Allowing API projects to become responsible for Product business behaviour.
- Translating Product error kinds to status codes in individual endpoint handlers.
- Returning 400 for business rule violations, or 422 for request validation failures.
- Returning error responses that are not problem details.
- Passing HTTP headers to the Product.
- Partially implementing an optional standard that the system has not adopted.
- Setting `AllowedHosts` to `*`.
- Returning absolute URLs built from the request's `Host` in `Location` headers or other links, including through `TypedResults.CreatedAtRoute` or `TypedResults.AcceptedAtRoute`.
- Partitioning rate limits by full IPv6 address, or treating IPv4-mapped IPv6 addresses as IPv6.

## 15. Exceptions

Exceptions to this standard MUST be justified by a technical requirement.

Exceptions SHOULD be documented alongside the relevant implementation or in an appropriate ADR where the decision has wider architectural implications.

Framework or integration requirements MAY justify alternative implementation approaches where they cannot reasonably be avoided.

## 16. Compliance

All new HTTP API implementations MUST comply with this standard.

Code reviews SHOULD check compliance, particularly around feature organisation, endpoint responsibilities, HTTP semantics, validation, error handling, security and API contracts. Systems that adopt an optional standard (section 8) MUST also comply with it.

Automated analyzers and automated tests SHOULD enforce requirements where practical.

## 17. Related documents

- ARCH-001 — .NET Product Architecture Standard
- CODE-001 — .NET Coding Standards
- SQL-001 — SQL Server Database Standard
- API-002 — HTTP API Authentication and Authorisation Standard (optional)
- API-003 — HTTP API Pagination Standard (optional)
- API-004 — HTTP API Versioning Standard (optional)
- API-005 — HTTP API Concurrency and ETag Standard (optional)
- API-006 — HTTP API Idempotency Key Standard (optional)

## 18. Change history

| Version | Change |
|---|---|
| 1.0 | Initial API coding standard |
| 1.1 | Aligned test categories with ARCH-001 (integration tests mock external dependencies; acceptance tests use Testcontainers) and feature folder layout with ARCH-001 use-case subfolders |
| 1.2 | Defined the API versioning strategy: major versions by URL path or query string (one method per API), breaking-change rules, Asp.Versioning implementation, and deprecation and retirement |
| 1.3 | Defined Product error kinds and their mapping to HTTP status codes, the 400/422 distinction, and the required problem details format |
| 1.4 | Made ETags mandatory for versioned resources; defined ETag format, required `If-Match` with `428`/`400`/`412` responses, conditional reads with `304`, CORS and OpenAPI requirements |
| 1.5 | Defined collection pagination: mandatory cursor-based keyset pagination, page contract, page size limits, protected cursors, sorting and filtering conventions |
| 1.6 | Defined partial updates: JSON Merge Patch only, absent/null/value semantics, array replacement, rejection of unknown properties, and `Optional<T>` patch contracts |
| 1.7 | Defined JSON serialisation: System.Text.Json with central configuration, camelCase names, strict request handling, string enums, UTC ISO 8601 dates, number and money representation; adding enum values is now non-breaking |
| 1.8 | Defined idempotency: retry behaviour of idempotent methods, `Idempotency-Key` support for `POST`, replay, conflict and key-reuse responses, storage and scoping requirements |
| 1.9 | Defined long-running operations: `202 Accepted` with `Location` and `Retry-After`, operation status resource, final statuses, cancellation, and durable processing by a Worker Port |
| 1.10 | Replaced logging and correlation with API observability requirements, referencing CODE-001 section 4.11 |
| 1.11 | Prohibited passing external service responses through to API callers |
| 1.12 | Required endpoints to call one Product entry point; defined resource identifier rules; defined QUERY implementation; required OpenAPI 3.2 |
| 1.13 | Defined authentication, authorisation, request limits, transport and response headers, and OpenAPI exposure; added request timeouts and output caching; defined acceptance test hosting and authentication |
| 1.14 | Moved the Product result and error types and the error kinds to ARCH-001 section 5.5; section 9.5 now defines only the HTTP mapping |
| 1.15 | Updated error mapping and endpoint examples for C# 15 union results and the closed `Error` hierarchy; required exhaustive `switch` expressions |
| 1.16 | Used the framework constants `HttpMethods.Query` and `MediaTypeNames.Application.Json` in the QUERY example, in place of project-defined constants |
| 1.17 | Moved route, endpoint-name and authorisation policy constants into the owning feature; the version segment belongs to shared versioning infrastructure; updated examples |
| 1.18 | Moved authentication and authorisation to API-002, pagination to API-003, versioning to API-004, and datastore versioning and ETags to API-005, each an optional standard adopted per system; section 8 now defines how optional standards are adopted; examples no longer assume a versioned route |
| 1.19 | Moved the `Idempotency-Key` header for `POST` requests to API-006, an optional standard; section 5.7 keeps the idempotent behaviour of `GET`, `QUERY`, `PUT` and `DELETE` |
| 1.20 | Placed a feature's route, endpoint-name and other constants classes in its `Constants` folder; updated examples |
| 1.21 | Endpoints call the feature's Product service for operations with business rules, and may use the Product's `DbContext` directly for operations without them; request contracts may implement Product input interfaces; updated the endpoint example |
| 1.22 | Required route template constants to be named for the operation they route, with one constant per operation even where templates are the same; declared members of internal example types `internal` (CODE-001 section 4.1) |
| 1.23 | Prohibited enum properties in contracts; replaced section 6.4.4 Enums with Fixed sets of values, using enumeration classes or closed hierarchies with a central `JsonConverter`; removed `JsonStringEnumConverter` from the serialiser configuration |
| 1.24 | Required IP-partitioned rate limits to group IPv6 clients by /64 network and to convert IPv4-mapped addresses to IPv4; required `AllowedHosts` to list the API's host names, defaulting to `localhost` and never `*`; added tests for both |
| 1.25 | Required `Location` headers and other returned links to be relative paths built with `LinkGenerator.GetPathByName`; prohibited `CreatedAtRoute` and `AcceptedAtRoute`; added a test requirement |

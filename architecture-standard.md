---
title: .NET Product Architecture Standard
id: ARCH-001
category: architecture-standard
domain: software-architecture
technology:
  - .NET
  - C#
status: approved
authority: mandatory
version: 1.10
owner: Engineering
created: 2026-12-07
last-reviewed: 2026-12-09
applies-to:
  - .NET products
tags:
  - dotnet
  - architecture
  - product
  - ports
  - vertical-slicing
  - data-access
  - testing
related:
  - CODE-001
  - API-001
---

# .NET Product Architecture Standard

## 1. Purpose

This standard defines the architectural conventions for building .NET products.

The architecture is based on a single **Product** with one or more **Ports**.

The Product contains the domain concepts, business rules, features and functionality that implement the product's capabilities.

Ports provide mechanisms for external actors to interact with the Product. They adapt external interactions to Product functionality and compose the dependencies required by the features they expose.

The architecture should favour:

- Clear ownership of product behaviour.
- Feature-oriented organisation.
- Minimal architectural overhead.
- Explicit dependency composition.
- Strong separation between Product and Port responsibilities.
- Straightforward data access without unnecessary abstractions.
- Independently testable Product behaviour.

Implementation conventions are defined separately in CODE-001.

## 2. Scope

### 2.1 Applies to

- New .NET products.
- New Ports added to existing products.
- Changes to Product features and dependencies.
- Data access architecture.
- Solution and project organisation.
- Unit, integration and acceptance testing.

### 2.2 Does not prescribe

- A specific database or persistence technology.
- A specific dependency injection container.
- A specific hosting model.
- A specific unit-testing framework.
- A mandatory application or infrastructure layering model.

## 3. Architectural model

### 3.1 Product

A Product is the central implementation of the software's capabilities.

It contains:

- Domain concepts and business rules.
- Product features and their associated behaviour.
- Product functionality exposed to consuming Ports.
- Product-level abstractions and contracts where required.

The Product and Domain are one and the same. There is no separate Domain project or layer.

The Product must remain independent of the Ports through which it is consumed.

### 3.2 Ports

A Port provides a mechanism for an external actor to use the Product.

Examples include:

- API — HTTP-based access.
- CLI — command-line access.
- MCP — Model Context Protocol access.
- Worker — background or message-driven access.

Ports are responsible for:

- Translating external requests into Product operations.
- Handling transport-specific concerns.
- Selecting the Product features they expose.
- Composing the dependencies required by those features.
- Implementing feature-level extension blocks.
- Translating Product results into the appropriate external response.

Ports must not independently implement Product business rules.

### 3.3 Dependency direction

Ports depend on the Product. The Product must not depend on a specific Port.

External actors interact with a Port, which invokes the Product.

```text
External actors
      |
      v
+-----------------------------+
|            Ports            |
|                             |
|  API   CLI   MCP   Worker   |
|                             |
|  Feature composition        |
|  Dependency registration   |
+-----------------------------+
      |
      v
+-----------------------------+
|           Product           |
|                             |
|  Features                   |
|  Domain concepts            |
|  Business rules             |
|  Product functionality      |
+-----------------------------+
```

The Product does not own or implement Port-specific dependency composition.

### 3.4 Architectural boundaries

The following boundaries must be maintained:

- Product functionality belongs in the Product.
- Transport-specific behaviour belongs in the relevant Port.
- Dependency composition belongs in the consuming Port.
- Feature-level extension blocks used for Port composition belong in the Port project.
- Tests must verify behaviour at the appropriate architectural boundary.

## 4. Solution and project organisation

### 4.1 Solution structure

A typical solution should follow this structure:

```text
MyProduct.slnx
|
+-- src/
|   |
|   +-- MyProduct.Product/
|   |   +-- Features/
|   |
|   +-- MyProduct.Api/
|   |   +-- Features/
|   |
|   +-- MyProduct.Cli/
|   |   +-- Features/
|   |
|   +-- MyProduct.Mcp/
|   |   +-- Features/
|   |
|   +-- MyProduct.Worker/
|       +-- Features/
|
+-- tests/
    |
    +-- MyProduct.UnitTests/
    |   +-- Features/
    |
    +-- MyProduct.IntegrationTests/
    |   +-- Features/
    |
    +-- MyProduct.AcceptanceTests/
        +-- Features/
```

The Product project is named `{ProductName}.Product`, for example `MyProduct.Product`, and its root namespace matches the project name. Each Port is named `{ProductName}.{PortType}`, for example `MyProduct.Api`. The `.Product` suffix keeps the Product project distinguishable from the Ports and from the solution name.

Only create the Ports that the Product actually requires.

There is no requirement to create separate Domain, Application or Infrastructure projects.

### 4.2 Explicit Features folders

Every project must contain an explicit `Features` folder.

This applies to:

- The Product project.
- Every Port project.
- Every test project.

The `Features` folder is the primary organisational boundary for feature-specific functionality.

### 4.3 Feature organisation

Features must be organised by business capability.

In the Product, a feature folder contains the feature's entities, its service and input interfaces where it has business rules (section 5.4), and its supporting types. In a Port, a feature folder contains a subfolder for each use case the Port exposes.

For example:

```text
MyProduct.Product/
    Features/
        Timesheets/
            Constants/
            TimesheetEntry.cs
            TimesheetService.cs
            IRecordTimesheetEntry.cs
        Customers/
            Constants/
            Customer.cs

MyProduct.Api/
    Features/
        Timesheets/
            RecordEntry/
            GetEntry/
        Customers/
            Create/
            Get/
            Update/
```

The exact internal organisation of a feature is determined by its complexity.

Features should be cohesive and avoid unnecessary technical layers or abstractions.

### 4.4 Supporting types belong to their owner

A feature folder contains everything the feature owns, not only its use cases. Constants, configuration settings classes, authorisation policies, log message definitions, error codes and similar supporting types must be placed in the folder of the feature that owns them.

Constants classes owned by a feature, including error codes, route templates, endpoint names and policy names, must be placed in a `Constants` folder directly beneath the feature folder, for example `Features/Customers/Constants/CustomerErrorCodes.cs`. This applies to constants used by a single use case as well as those shared by the feature's use cases. Their namespace follows the folder, for example `MyProduct.Product.Features.Customers.Constants`. Private constants declared inside the class that uses them stay in that class.

Supporting types that genuinely serve more than one feature must be placed with the shared functionality that gives them their meaning, for example a Port's versioning or security infrastructure. They must not be collected into project-wide folders or classes organised by kind, such as a `Constants` or `Settings` folder, or a single `RouteConstants` class for every feature.

For example:

```text
MyProduct.Api/
|
+-- Features/
|   +-- Customers/
|       +-- CustomersExtensions.cs
|       +-- Constants/
|       |   +-- CustomerRouteConstants.cs
|       |   +-- CustomerEndpointNameConstants.cs
|       |   +-- CustomerPolicyConstants.cs
|       +-- Create/
|       +-- Get/
|
+-- Infrastructure/
    +-- Versioning/
    |   +-- ApiVersionConstants.cs
    |   +-- VersioningExtensions.cs
    +-- Security/
        +-- AuthenticationSettings.cs
        +-- AuthenticationExtensions.cs
```

## 5. Product organisation

### 5.1 Feature ownership

The Product owns the implementation of its features.

Features contain the behaviour, business rules and functionality required to fulfil their responsibilities.

Product features must not contain Port-specific dependency composition.

### 5.2 Business logic

Business rules must reside in the Product.

Ports should remain concerned with external interaction, transport-specific behaviour, input validation and dependency composition.

Validating input, such as required values, formats, lengths and ranges, is the responsibility of the Port that receives it (for HTTP APIs, API-001 section 7). Product business rules are the rules that go beyond a single input: rules that depend on stored state or on several values together, for example that a timesheet entry must not overlap another entry for the same person. A rule that a Port can check from the input alone is input validation, not a Product business rule.

Business rules must not be duplicated across different Ports.

### 5.3 Product independence

The Product must not reference or depend on:

- API-specific types or frameworks.
- CLI-specific types or frameworks.
- MCP-specific types or frameworks.
- Worker or hosting-specific types.
- Port-specific extension blocks or composition mechanisms.

The Product should expose functionality through its own types and contracts.

### 5.4 Feature services

Ports invoke Product business rules through feature services. Every Port, including APIs, CLIs, MCP servers and Workers, calls the Product in the same way.

#### 5.4.1 When a service is used

1. An operation that has Product business rules (section 5.2) must be performed by a method of the feature's service. The Port must call the service and must not perform that operation, or any part of it, through the `DbContext` itself.
2. An operation that has no Product business rules, such as retrieving a resource by its identifier or deleting it, may be performed directly by the Port with the Product's `DbContext`, without a service.
3. A service must not be created, and a service method must not be added, only to pass an operation through to the `DbContext`.

#### 5.4.2 Shape

1. A feature that has business rules must have exactly one service: a `public sealed` class in the feature folder, named `{Feature}Service`, for example `Features/Timesheets/TimesheetService.cs`.
2. The service must have one public method for each operation that has business rules, named after the operation, for example `RecordEntryAsync`.
3. Each method must take its input as its first parameter and a `CancellationToken` as its last parameter, and must return the Product's result type: `Task<Result<TOutput>>` where the operation produces an output, or `Task<Result>` where it does not. Expected business failures are returned as Product errors (section 5.5), not thrown.
4. Inbound data is defined by the Product as an interface in the feature folder, named after the operation, for example `IRecordTimesheetEntry`. The interface declares only the read-only properties the operation needs. The Port provides a model that implements it, which may be its own request contract. Where the only input is a single identifier, the identifier may be passed directly instead.
5. Outbound data must be Product types: the feature's entities or Product-defined records. Ports translate them into their own representations.
6. Services must not reference Port types. They see Port models only through the Product's input interfaces.
7. Input interfaces, entities, Product-defined records and service signatures must not use enums. A fixed set of values must be an enumeration class or a closed hierarchy (CODE-001 section 4.2).
8. Services must receive their dependencies through constructor injection.

#### 5.4.3 Invocation

1. Ports must depend on the service class directly. Interfaces must not be created for services, because they are not a boundary that needs to be substituted (CODE-001 section 4.2).
2. Ports must call service methods directly. Mediator, command-dispatch and pipeline libraries, such as MediatR, must not be used.
3. Cross-cutting concerns, such as validation, authorisation and telemetry, are applied by the Port before calling the service (for example by API endpoint filters) or inside the service. They must not be applied through a dispatch pipeline.
4. A Port must call at most one service method for each request, command, tool call or message. Where it calls one, it must not also change data through the `DbContext` for that request.
5. A service must not call another feature's service. Behaviour shared between features must be placed in Product types that both services use.
6. Services must be registered with a scoped lifetime, in the feature-level extension block of the consuming Port (section 6.2).
7. A service method is the unit of work. It must complete or roll back all of its changes before returning. Where a Port performs an operation directly, the Port's handler is the unit of work and must save its changes once.

Example of a feature service:

```csharp
namespace MyProduct.Product.Features.Timesheets;

public interface IRecordTimesheetEntry
{
    Guid PersonId { get; }

    DateTimeOffset StartsAt { get; }

    DateTimeOffset EndsAt { get; }
}

public sealed class TimesheetService(MyProductDbContext dbContext)
{
    public async Task<Result<TimesheetEntry>> RecordEntryAsync(
        IRecordTimesheetEntry entry,
        CancellationToken cancellationToken)
    {
        var overlapsExistingEntry = await dbContext.TimesheetEntries.AnyAsync(
            existingEntry => existingEntry.PersonId == entry.PersonId
                && existingEntry.StartsAt < entry.EndsAt
                && entry.StartsAt < existingEntry.EndsAt,
            cancellationToken);

        if (overlapsExistingEntry)
        {
            return new Error.Conflict(
                TimesheetErrorCodes.EntryOverlaps,
                "The entry overlaps another entry for the same person.");
        }

        var timesheetEntry = TimesheetEntry.Record(entry.PersonId, entry.StartsAt, entry.EndsAt);

        dbContext.TimesheetEntries.Add(timesheetEntry);
        await dbContext.SaveChangesAsync(cancellationToken);

        return timesheetEntry;
    }
}
```

Example of an API Port calling it, with a request contract that implements the input interface:

```csharp
internal sealed record RecordTimesheetEntryRequest(Guid PersonId, DateTimeOffset StartsAt, DateTimeOffset EndsAt)
    : IRecordTimesheetEntry;

private static async Task<Results<Created<TimesheetEntryResponse>, ProblemHttpResult>> HandleAsync(
    RecordTimesheetEntryRequest request,
    TimesheetService timesheetService,
    HttpContext httpContext,
    LinkGenerator linkGenerator,
    CancellationToken cancellationToken)
{
    var entryResult = await timesheetService.RecordEntryAsync(request, cancellationToken);

    return entryResult switch
    {
        TimesheetEntry entry => TypedResults.Created(
            linkGenerator.GetPathByName(
                httpContext,
                TimesheetEndpointNameConstants.GetEntry,
                new RouteValueDictionary
                {
                    [TimesheetRouteConstants.TimesheetEntryIdRouteValue] = entry.ExternalId,
                }),
            TimesheetEntryResponse.From(entry)),
        Error error => error.ToProblem(),
    };
}
```

Example of an API Port performing an operation without business rules directly:

```csharp
private static async Task<Results<Ok<TimesheetEntryResponse>, ProblemHttpResult>> HandleAsync(
    Guid timesheetEntryId,
    MyProductDbContext dbContext,
    CancellationToken cancellationToken)
{
    var entry = await dbContext.TimesheetEntries
        .AsNoTracking()
        .Where(timesheetEntry => timesheetEntry.ExternalId == timesheetEntryId)
        .Select(timesheetEntry => TimesheetEntryResponse.From(timesheetEntry))
        .SingleOrDefaultAsync(cancellationToken);

    return entry is null
        ? TimesheetErrors.EntryNotFound(timesheetEntryId).ToProblem()
        : TypedResults.Ok(entry);
}
```

### 5.5 Results and errors

The result and error types are the contract between the Product and every Port. Each Port translates them into its own representation.

#### 5.5.1 Result and error types

1. Product features must return expected business failures as an explicit result, not by throwing exceptions.
2. The result and error types must use C# 15 union types and closed hierarchies, so that the compiler checks that every Port handles every outcome.
3. The Product must define exactly these result types:
   - `Result<TValue>`: a union of `TValue` and `Error`, for service methods that produce an output.
   - `Result`: a union of `Success` and `Error`, for service methods that produce no output. `Success` is a sealed record with a single shared instance.
4. The Product must define `Error` as a `closed` record class. Each error kind (section 5.5.2) must be a `sealed` record nested within `Error` and deriving directly from it.
5. `Error` must contain:
   - A stable, machine-readable `Code` that identifies the specific failure, for example `customers.email-already-registered`.
   - A human-readable `Message` that is safe to show to the caller.
6. The result and error types must be defined in the Product project, outside the `Features` folder, because they are shared by every feature.
7. `TValue` must not be `Error`, `Success` or a type derived from them.
8. Service methods must always return either a value or an error. A result must never be default-initialised, because a default union contains `null`.
9. Error codes must be defined as named constants in the `Constants` folder of the feature that owns them (section 4.4, CODE-001 section 4.6).
10. Errors must not contain HTTP types, status codes, exit codes or any other Port-specific concept.
11. Error codes are part of the public contract of every Port that exposes them. Changing or removing a code is a breaking change.
12. Product services must translate datastore concurrency failures, such as `DbUpdateConcurrencyException` or a failed stored procedure version check, into an `Error.VersionMismatch`. A Port that performs an operation directly (section 5.4.1) must do the same, so that the failure reaches its shared error mapping.
13. Unexpected failures must not be returned as Product errors. They are thrown as exceptions and handled by each Port's centralised error capture.
14. Third-party result libraries must not be used.

#### 5.5.2 Error kinds

The Product must define only the following error kinds, as `sealed` records nested in `Error`:

| Error kind | Meaning |
|---|---|
| `Error.NotFound` | The requested resource, or a resource the operation depends on, does not exist. |
| `Error.Conflict` | The operation conflicts with the current state of the resource, for example a duplicate or an invalid state transition. |
| `Error.VersionMismatch` | The expected version does not match the stored version. |
| `Error.RuleViolation` | The input is valid but breaks a business rule or invariant. |
| `Error.Forbidden` | The caller is known, but a business rule denies them this operation. |

1. Individual features must not add error kinds. Adding a kind requires a change to this standard, and every Port standard must then define how the new kind is mapped.
2. Because `Error` is closed, adding a kind causes every Port mapping that does not handle it to fail to build (section 5.5.3).
3. Product errors are deterministic. A Port must not retry an operation because it returned a Product error.

#### 5.5.3 Consuming results and mapping errors

1. Ports must consume results with a `switch` expression over the result union, and must map errors with a `switch` expression over the `Error` hierarchy.
2. These `switch` expressions must not contain a discard (`_`) or `var` arm. The compiler then reports every unhandled case as warning CS8509, which the build treats as an error (CODE-001 section 4.10.2).
3. Each Port must map every error kind to its own representation, for example an HTTP status code, a CLI exit code, an MCP tool error, or a failed operation status for a Worker.
4. Each Port must implement its error mapping once, as shared Port infrastructure, and must not translate error kinds in individual handlers.
5. The mapping for HTTP APIs is defined in API-001 section 9.5.

Example of the result and error types:

```csharp
namespace MyProduct.Product;

public union Result<TValue>(TValue, Error);

public union Result(Success, Error);

public sealed record class Success
{
    private Success()
    {
    }

    public static Success Instance { get; } = new();
}

public closed record class Error(string Code, string Message)
{
    public sealed record class NotFound(string Code, string Message) : Error(Code, Message);

    public sealed record class Conflict(string Code, string Message) : Error(Code, Message);

    public sealed record class VersionMismatch(string Code, string Message) : Error(Code, Message);

    public sealed record class RuleViolation(string Code, string Message) : Error(Code, Message);

    public sealed record class Forbidden(string Code, string Message) : Error(Code, Message);
}
```

Example of a service method returning a value or an error:

```csharp
if (emailAlreadyRegistered)
{
    return new Error.Conflict(
        CustomerErrorCodes.EmailAlreadyRegistered,
        "A customer with this email address is already registered.");
}

return customerDetails;
```

Both values convert implicitly to `Result<CustomerDetails>`.

Ports that perform operations directly report failures with the same `Error` types, so that they pass through the same error mapping. Each feature should provide factories for the errors that its Ports raise, for example `TimesheetErrors.EntryNotFound(timesheetEntryId)`.

## 6. Port implementation and composition

### 6.1 Port responsibilities

Each Port provides a focused adapter for its interaction mechanism.

Examples:

- An API exposes Product capabilities through HTTP endpoints.
- A CLI exposes Product capabilities through commands and arguments.
- An MCP server exposes Product capabilities through tools and resources.
- A Worker invokes Product capabilities in response to background work or messages.

Ports should:

- Select the Product features they expose.
- Compose the dependencies required by those features.
- Translate external input into Product operations.
- Invoke the Product.
- Translate results into transport-specific output.

### 6.2 Feature-level extension blocks

Dependency composition must be implemented within the consuming Port.

Composition must be organised into feature-level extension blocks within the Port's `Features` folder.

For example:

```text
MyProduct.Api/
|
+-- Features/
|   |
|   +-- Customers/
|   |   +-- CustomersExtensions.cs
|   |   +-- Create/
|   |   +-- Get/
|   |
|   +-- Orders/
|       +-- OrdersExtensions.cs
|       +-- Create/
|       +-- Get/
|
+-- Program.cs
```

`CustomersExtensions` belongs to `MyProduct.Api`, not `MyProduct.Product`.

It is responsible for composing the dependencies required to expose and execute the Customer features through the API.

A CLI Port can have its own `CustomersExtensions` extension block, composing the same Product functionality for command-line interaction.

Each Port controls its own composition and can expose a different subset of Product features.

### 6.3 Composition example

An API Port might invoke its feature-level extension blocks during startup:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.RegisterCustomersDependencies();
builder.RegisterOrdersDependencies();

var app = builder.Build();

app.AddCustomersFeature();
app.AddOrdersFeature();

app.Run();
```

The extension blocks are defined in the API project and own the registration and composition required by their respective features.

The exact implementation depends on the Product's feature contracts and required dependencies.

## 7. Data access architecture

Data access should use the simplest appropriate mechanism. Avoid introducing repository abstractions that duplicate capabilities already provided by the underlying technology.

### 7.1 Entity Framework

When Entity Framework or Entity Framework Core is used:

- Do not implement the repository pattern.
- The `DbContext`, its entity configuration and the entities belong to the Product.
- Feature services, and Ports performing operations without business rules (section 5.4.1), use the `DbContext` directly.
- Use EF Core querying, change tracking and persistence capabilities.
- Keep queries and persistence operations close to the feature that owns them.
- Use projections where appropriate to avoid loading unnecessary data.
- Use transactions where required to maintain consistency.

The `DbContext` already provides an abstraction over the underlying data store. Adding repositories around it generally introduces unnecessary indirection and can restrict access to EF Core functionality.

### 7.2 Stored procedures

When stored procedures are used for data access:

- Do not implement the repository pattern.
- Use feature-level extension blocks instead of repositories.
- Keep stored procedure access associated with the relevant feature.
- Use strongly typed parameters and results where practical.
- Avoid generic data access abstractions that obscure the stored procedure being executed.

Feature-level extension blocks used for dependency composition belong in the consuming Port project. They are responsible for registering and composing the dependencies required by the feature, including stored-procedure-backed implementations where applicable.

The Product remains responsible for its business behaviour and must not become dependent on a specific Port.

### 7.3 Repository pattern

The repository pattern must not be introduced as a default data access abstraction.

| Data access approach | Required approach |
|---|---|
| Entity Framework / EF Core | Use `DbContext` directly within features |
| Stored procedures | Use feature-level extension blocks instead of repositories |
| Other data access technologies | Use the simplest appropriate feature-oriented implementation |

A repository should not be introduced merely to wrap an existing data access API.

## 8. Testing architecture

Testing must be divided into three distinct categories:

1. Unit tests.
2. Integration tests.
3. Acceptance tests.

Each category has a defined responsibility and boundary.

### 8.1 Unit tests

Unit tests verify individual units of Product behaviour in isolation.

They should:

- Test focused behaviour.
- Avoid external infrastructure.
- Avoid unnecessary implementation coupling.
- Be fast and deterministic.

### 8.2 Integration tests

Integration tests verify interactions between Product features and their internal components.

They should:

- Exercise actual Product behaviour.
- Verify interactions between relevant components.
- Mock external dependencies.
- Avoid testing transport-specific behaviour.

Reqnroll should be used to express integration scenarios in business-readable form.

External dependencies are mocked so that integration tests remain focused on the Product's internal behaviour.

### 8.3 Acceptance tests

Acceptance tests verify externally observable Product behaviour through its Ports.

They should:

- Exercise the actual Port.
- Use real Product functionality.
- Avoid mocking external dependencies.
- Verify behaviour from the perspective of an external actor.
- Include the relevant real dependencies or test infrastructure.

Reqnroll should be used to express acceptance scenarios.

Where appropriate, Testcontainers should be used to provide real dependencies such as databases and message brokers.

Where a real dependency cannot be run in a container, such as a third-party HTTP service, an HTTP simulator such as WireMock.Net should be run with Testcontainers in its place. This is not mocking: the Port, the Product, the real client and its resilience pipeline are all exercised over HTTP. Mocking libraries must not be used in acceptance tests.

Acceptance tests should validate the complete interaction path:

```text
External actor
      |
      v
     Port
      |
      v
   Product
      |
      v
External dependencies
```

### 8.4 Test project naming

The following project names are the standard:

```text
MyProduct.UnitTests
MyProduct.IntegrationTests
MyProduct.AcceptanceTests
```

Use `AcceptanceTests` rather than `PortTests`.

Acceptance testing describes the purpose of the tests — verifying externally observable behaviour — rather than the implementation detail of which Port is exercised.

Each test project must organise its tests under an explicit `Features` folder.

The AcceptanceTests project must always exist. The UnitTests and IntegrationTests projects must be created when the Product has behaviour for them to test, such as a feature service, and need not exist before then.

## 9. Architectural requirements

The following requirements are mandatory.

| ID | Requirement |
|---|---|
| ARCH-001-01 | A Product must have one central Product implementation. |
| ARCH-001-02 | Domain concepts and business rules must reside within the Product. |
| ARCH-001-03 | Ports must provide mechanisms for external actors to interact with the Product. |
| ARCH-001-04 | Ports must depend on the Product; the Product must not depend on specific Ports. |
| ARCH-001-05 | Ports must not independently implement Product business rules. |
| ARCH-001-06 | Every project must contain an explicit `Features` folder. |
| ARCH-001-07 | Product code must be organised by feature or business capability. |
| ARCH-001-08 | Feature dependency composition must reside within the consuming Port. |
| ARCH-001-09 | Ports must organise dependency composition into feature-level extension blocks. |
| ARCH-001-10 | Port-specific extension blocks must not reside in the Product project. |
| ARCH-001-11 | Each Port must independently select and compose the Product features it exposes. |
| ARCH-001-12 | When using Entity Framework, features must use `DbContext` directly rather than the repository pattern. |
| ARCH-001-13 | When using stored procedures, feature-level extension blocks must be used instead of the repository pattern. |
| ARCH-001-14 | Unit tests must verify individual units of behaviour without external infrastructure. |
| ARCH-001-15 | Integration tests must exercise Product behaviour while mocking external dependencies. |
| ARCH-001-16 | Acceptance tests must exercise actual Ports without mocking external dependencies. |
| ARCH-001-17 | The solution must contain an AcceptanceTests project, and separate UnitTests and IntegrationTests projects once the Product has behaviour for them to test. |
| ARCH-001-18 | Operations with Product business rules must be performed by a method of the feature's single `public sealed` service, returning the Product's result type. Operations without business rules may be performed by the Port with the `DbContext`. |
| ARCH-001-19 | Ports must call services directly, without interfaces or mediator libraries. |
| ARCH-001-20 | A Port must call at most one service method for each request, command, tool call or message, and must not also change data through the `DbContext` when it does. |
| ARCH-001-21 | A service must not call another feature's service. Service inputs are Product-defined interfaces that Port models implement; outputs are Product types. |
| ARCH-001-22 | Expected business failures must be returned as Product errors using the Product's `Result` union types and closed `Error` hierarchy, not thrown as exceptions. |
| ARCH-001-23 | Product errors must use only the error kinds defined in section 5.5.2, and must not contain Port-specific concepts. |
| ARCH-001-24 | Each Port must map every error kind once, as shared Port infrastructure, using `switch` expressions without discard or `var` arms. |
| ARCH-001-25 | Constants, settings and other supporting types must be placed with the feature or shared functionality that owns them, not in project-wide folders or classes organised by kind. A feature's constants classes must be placed in its `Constants` folder. |

## 10. Prohibited and discouraged approaches

The following approaches are prohibited or discouraged:

- Creating separate Domain, Application or Infrastructure projects as mandatory architectural layers.
- Duplicating Product business rules in Ports.
- Organising the Product primarily around technical layers.
- Omitting the explicit `Features` folder from any project.
- Allowing the Product to depend on a specific Port.
- Placing Port-specific dependency composition in the Product.
- Placing Port-owned feature-level extension blocks in the Product project.
- Collecting constants or settings for every feature into project-wide `Constants` or `Settings` folders or classes.
- Centralising all feature composition in a location unrelated to the consuming Port.
- Introducing the repository pattern when using Entity Framework.
- Introducing the repository pattern when using stored procedures.
- Mocking external dependencies in acceptance tests.
- Using acceptance tests as a substitute for focused unit and integration tests.
- Introducing abstractions without a clear requirement.
- Using mediator, command-dispatch or pipeline libraries, such as MediatR, to invoke Product features.
- Creating interfaces for feature services.
- Calling one feature's service from another.
- Referencing Port types from a service, or returning Port contracts or Port framework types from it.
- Using enums in the Product's entities, records, input interfaces or service signatures.
- Performing any part of an operation that has Product business rules in a Port, or through the `DbContext` alongside a service call.
- Creating services or service methods that only pass an operation through to the `DbContext`.
- Treating input validation that a Port can perform as a Product business rule.
- Throwing exceptions to report expected business failures.
- Including HTTP status codes, exit codes or other Port-specific concepts in Product errors.
- Adding error kinds in individual features.
- Retrying an operation because it returned a Product error.
- Using third-party result libraries.
- Using discard (`_`) or `var` arms when switching over results or errors.

## 11. Exceptions

Any deviation from this standard must have a documented architectural justification.

Exceptions should be recorded in an Architecture Decision Record (ADR), including:

- The requirement being deviated from.
- The reason for the deviation.
- The consequences and trade-offs.
- Any conditions or limitations.
- Whether the exception is temporary or permanent.

## 12. Compliance

New products and significant architectural changes should be reviewed against this standard.

Reviews should verify:

- The separation between Product and Ports.
- Explicit `Features` folders in all projects.
- Feature-oriented Product organisation.
- Port-owned feature-level dependency composition.
- Correct dependency direction.
- Independent composition of features by each Port.
- Appropriate data access patterns.
- Appropriate separation of unit, integration and acceptance testing.
- Compliance with CODE-001.

## 13. Related documents

- CODE-001 — .NET Coding Standards.
- API-001 — .NET API Coding Standard.

## 14. Change history

| Version | Date | Description |
|---|---|---|
| 1.0 | 2026-12-07 | Initial architecture standard. |
| 1.1 | 2026-12-08 | Allowed HTTP simulators run with Testcontainers in acceptance tests where a real dependency cannot be run in a container. |
| 1.2 | 2026-12-08 | Defined feature entry points: shape, naming, result type, direct invocation without mediators, and one entry point per request. |
| 1.3 | 2026-12-08 | Moved the Product result and error types and the error kinds from API-001 into a new section 5.5, and required every Port to map error kinds once. |
| 1.4 | 2026-12-08 | Redefined results as C# 15 union types and errors as a closed record hierarchy; required exhaustive `switch` expressions without discard arms; prohibited third-party result libraries. |
| 1.5 | 2026-12-08 | Named the Product project `{ProductName}.Product`, with a matching root namespace, and updated the examples. |
| 1.6 | 2026-12-08 | Added section 4.4 and ARCH-001-25: constants, settings and other supporting types are placed with the feature or shared functionality that owns them, not in project-wide folders organised by kind. |
| 1.7 | 2026-12-09 | Required a feature's constants classes, including error codes, to be placed in a `Constants` folder beneath the feature folder, with a matching namespace. |
| 1.8 | 2026-12-09 | Replaced per-use-case entry points with one service per feature, used only for operations with Product business rules; operations without business rules may be performed by the Port with the Product's `DbContext`; service inputs are Product-defined interfaces implemented by Port models; input validation is a Port responsibility; UnitTests and IntegrationTests projects are created once there is Product behaviour to test. |
| 1.9 | 2026-12-09 | Prohibited enums in the Product's entities, records, input interfaces and service signatures; fixed sets of values use enumeration classes or closed hierarchies (CODE-001 section 4.2). |
| 1.10 | 2026-12-09 | Updated the API Port example to return a relative `Location` (API-001 section 5.5). |

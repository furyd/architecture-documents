---
title: ".NET Coding Standards"
id: CODE-001
category: coding-standard
domain: ".NET"
technology:
  - C#
status: approved
authority: mandatory
version: 1.16
owner: Engineering
created: 2026-12-07
last-reviewed: 2026-12-09
applies-to:
  - .NET products
  - Product, Port and test projects
tags:
  - dotnet
  - csharp
  - coding-standards
  - naming
  - testing
  - build-configuration
  - observability
  - resilience
related:
  - ARCH-001
---

# CODE-001 — .NET Coding Standards

## 1. Purpose

Define mandatory coding conventions for .NET and C# projects to promote readability, maintainability, consistency and testability.

These standards apply to all production code, test code, supporting code and project tooling written in C#.

## 2. Scope

These standards apply to:

- Product projects
- API, CLI, MCP, Worker and other Port projects
- Unit, integration and acceptance test projects
- Test fixtures, test data builders and mocks
- Supporting libraries and shared code

Architecture and project organisation are defined separately in ARCH-001.

## 3. Normative language

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are used as normative requirements.

- **MUST / MUST NOT**: Mandatory requirements.
- **SHOULD / SHOULD NOT**: Expected practice unless there is a justified reason to deviate.
- **MAY**: Optional practice.

## 4. Coding standards

### 4.1 Visibility and encapsulation

1. Classes, members and types MUST have the narrowest visibility appropriate to their use.
2. Implementation details MUST remain private or internal unless wider visibility is genuinely required.
3. Production visibility MUST NOT be increased solely to support testing.
4. `InternalsVisibleTo` MUST NOT be used to expose implementation details to test projects.
5. Non-public implementation MUST be tested through the first available public endpoint.
6. Reflection MUST NOT be used as a means of testing private implementation details.
7. Members of an `internal` or `private` type MUST be declared `internal` or narrower, including extension members, endpoint handlers and constants. A `public` modifier on such a member widens nothing and misstates its reach.
8. A member of a non-public type MAY be `public` only when the language or a framework requires it:
   - an implementation of an interface member or an override;
   - a constructor that a dependency injection container calls;
   - a property that configuration binding or serialisation sets or reads;
   - a property that Entity Framework Core maps by convention;
   - a positional record parameter;
   - a method that a test framework or binding framework discovers by reflection, such as a Reqnroll step definition or hook.

### 4.2 Class design

1. Classes MUST be `sealed` wherever inheritance is not intentionally supported.
2. Composition MUST be preferred over inheritance.
3. Inheritance SHOULD only be used where there is a genuine and meaningful subtype relationship.
4. Classes SHOULD have a clear, focused responsibility.
5. Unnecessary abstractions, wrappers and layers MUST be avoided.
6. Interfaces SHOULD represent genuine boundaries, capabilities or contracts rather than being created automatically for every class.
7. Enums MUST NOT be used in public models or interfaces. These are the types that cross a boundary: the Product's entities, Product-defined records, input interfaces and service signatures, and a Port's request, response and message contracts. Enums MAY be used in implementation that does not cross a boundary.
8. A fixed set of values in a public model or interface MUST be represented by an enumeration class or a closed hierarchy. An enumeration class suits values that differ only in name and simple data. A closed hierarchy suits values that carry different data or behaviour, such as the Product's `Error` type (ARCH-001 section 5.5).
9. Conversion between such a type and another representation, such as a contract's JSON string or a database column, MUST be written once, as implicit conversion operators on the type or as a mapper, and not repeated where it is used. An implicit conversion MUST NOT throw or lose information. A conversion that can fail, such as parsing input, MUST be a factory or mapper method that reports the failure, for example `TryFrom`.

An enum accepts any value of its underlying integer type, cannot carry behaviour, and exposes its numeric values to anything that serialises or stores it. An enumeration class or closed hierarchy only ever holds a value it defines.

Example enumeration class:

```csharp
public sealed class TimesheetStatus
{
    public static readonly TimesheetStatus Draft = new("draft");
    public static readonly TimesheetStatus Submitted = new("submitted");
    public static readonly TimesheetStatus Approved = new("approved");

    private static readonly FrozenDictionary<string, TimesheetStatus> StatusesByValue =
        new[] { Draft, Submitted, Approved }.ToFrozenDictionary(status => status.Value);

    private TimesheetStatus(string value) => Value = value;

    public string Value { get; }

    public static IReadOnlyCollection<TimesheetStatus> All => StatusesByValue.Values;

    public static bool TryFrom(string value, [NotNullWhen(true)] out TimesheetStatus? status) =>
        StatusesByValue.TryGetValue(value, out status);

    public static implicit operator string(TimesheetStatus status) => status.Value;

    public override string ToString() => Value;
}
```

### 4.3 Naming

1. Names MUST be descriptive and representative of the purpose or meaning of the identifier.
2. Single-character or otherwise meaningless variable names MUST NOT be used.
3. Names such as `x`, `y`, `z`, `a`, `b`, `temp`, `obj` and `item` MUST NOT be used where a meaningful name can be provided.
4. This requirement applies to all code, including:
   - Production variables and parameters
   - Local variables and lambda parameters
   - Loop variables
   - Test variables and test data
   - Mock objects and mocked dependencies
   - Injected services and their constructor parameters
   - Test fixtures and helper methods
5. Names MUST describe the role of the value in its context, not merely its type.
6. Lambda parameters MUST be representative of the individual value being processed.

For example:

**Preferred:**

```csharp
var apples = new List<Apple>();

var ripeApples = apples.Where(apple => apple.IsRipe);
```

**Not permitted:**

```csharp
var a = new List<Apple>();

var result = a.Where(x => x.IsRipe);
```

The same principle applies to tests and mocks.

**Preferred:**

```csharp
var paymentGateway = Substitute.For<IPaymentGateway>();
var orderCheckout = new OrderCheckout(paymentGateway);
```

**Not permitted:**

```csharp
var mock = Substitute.For<IPaymentGateway>();
var service = new OrderCheckout(mock);
```

Names such as `index` or `count` are acceptable when they accurately describe their purpose. Conventional names may be used where they are meaningful within the context, but brevity MUST NOT take precedence over clarity.

### 4.4 Language and formatting

1. Nullable reference types MUST be enabled.
2. File-scoped namespaces MUST be used.
3. `var` MAY be used in place of an explicit type for any local variable, including where the type is not apparent from the assigned value. Descriptive variable names (section 4.3) carry the intent.
4. Explicit types MAY be used where the author judges that they improve readability. Code reviews and analyzers MUST NOT require an explicit type where `var` is valid.
5. Braces MUST be used for conditional statements and loops, including single-statement bodies.
6. Unnecessary braces MUST NOT be introduced around `using` statements.
7. Members MAY use either an expression body (`=>`) or a block body. The author chooses whichever reads better. Code reviews and analyzers MUST NOT require one form over the other.
8. Formatting MUST be consistent with the repository's configured formatting and analyzer rules (section 4.10).

### 4.5 Extension blocks and static members

1. C# extension blocks SHOULD be preferred over static extension methods when implementing extension functionality.
2. Extension blocks SHOULD be preferred over static utility classes when the functionality naturally extends an existing type or its instances.
3. Extension functionality MUST be placed in an appropriately named and scoped type.
4. Extension blocks MUST NOT be used merely to avoid creating a normal class or to disguise unrelated functionality.
5. Static classes and static methods MAY be used where the functionality is genuinely static and does not represent extension behaviour.
6. Extension functionality SHOULD be cohesive and closely related to the type being extended.

For example, when extending a collection with additional behaviour, prefer an extension block over a standalone static utility method.

### 4.6 Constants and string values

1. Named constants MUST be preferred over hard-coded string literals for repeated or semantically significant values.
2. Magic strings MUST NOT be scattered throughout the codebase.
3. Values such as configuration keys, claim names, header names, identifiers, well-known routes and protocol-specific values SHOULD be defined as named constants where appropriate.
4. Constants MUST have descriptive names that communicate their meaning.
5. Constants MUST be placed with the feature or functionality that owns them (ARCH-001 section 4.4). A feature's constants classes MUST be placed in a `Constants` folder directly beneath the feature folder, for example `Features/Customers/Constants/`, with a namespace that matches the folder. Project-wide `Constants` folders and catch-all constants classes, such as one `RouteConstants` class for every feature, MUST NOT be used.
6. Shared constants MUST only be introduced where there is a genuine shared meaning or ownership. They MUST be placed with the shared functionality that gives them their meaning, for example versioning or security infrastructure.
7. Constants MUST NOT be created unnecessarily for trivial, one-off string values where doing so would reduce readability.
8. Values that are expected to change at runtime or be supplied through configuration MUST NOT be represented as compile-time constants.
9. Where .NET or a referenced library already defines a constant for a value, that constant MUST be used. A project MUST NOT define its own constant for the same value. Examples include:
   - Media types: `System.Net.Mime.MediaTypeNames`, such as `MediaTypeNames.Application.Json` and `MediaTypeNames.Application.ProblemJson`.
   - HTTP header names: `Microsoft.Net.Http.Headers.HeaderNames`, such as `HeaderNames.IfMatch` and `HeaderNames.RetryAfter`.
   - HTTP methods and status codes: `HttpMethods`, such as `HttpMethods.Query`, and `StatusCodes`.
   - Registered JWT claim names: `JwtRegisteredClaimNames`, such as `JwtRegisteredClaimNames.Sub`.
   - Authentication scheme names: for example `JwtBearerDefaults.AuthenticationScheme`.
10. A project constants class MUST contain only values that no framework or referenced library defines, such as `application/merge-patch+json` or `Idempotency-Key`.

For example:

**Preferred:**

```csharp
private const string CustomerRoute = "/customers";
private const string IdempotencyKeyHeader = "Idempotency-Key";
```

**Not permitted:**

```csharp
app.MapGet("/customers", ...);

request.Headers["Idempotency-Key"];

private const string JsonMediaType = "application/json"; // Use MediaTypeNames.Application.Json.
```

Where a value is used in multiple places, the same named constant SHOULD be reused rather than repeating the literal.

### 4.7 Dependencies and object construction

1. Dependencies MUST be explicit.
2. Constructor injection SHOULD be used for dependencies required by a class.
3. Service locator patterns MUST NOT be used.
4. Composition MUST be preferred over inheritance.
5. Abstractions MUST NOT be introduced solely to make testing easier.
6. Dependencies SHOULD be limited to those actually required by the implementation.
7. Dependency registration and composition MUST follow the architecture defined in ARCH-001.

### 4.8 Asynchronous code

1. Asynchronous operations MUST use `async` and `await` appropriately.
2. `async void` MUST NOT be used except where required by framework event-handler contracts.
3. Cancellation tokens SHOULD be supported and propagated through asynchronous operations where cancellation is meaningful.
4. Synchronous blocking of asynchronous operations MUST be avoided.

### 4.9 Testing

1. Tests MUST verify observable behaviour rather than private implementation details.
2. Non-public implementation MUST be tested through the first available public endpoint.
3. Production visibility MUST NOT be changed to accommodate tests.
4. `InternalsVisibleTo` MUST NOT be used.
5. Tests MUST use descriptive names for variables, parameters, mocks and test data.
6. Mocked dependencies MUST have representative names that identify the dependency or its role.
7. Tests SHOULD be deterministic and independent of execution order.
8. Assertions MUST make the expected behaviour clear.
9. Test abstractions and helper code MUST NOT introduce unnecessary complexity.
10. Naming, extension block and constant conventions MUST apply equally to test code.

#### 4.9.1 Test tooling

The following tools MUST be used. Alternatives MUST NOT be introduced without an ADR.

| Purpose | Tool |
|---|---|
| Test framework | xUnit v3 |
| Integration and acceptance scenarios | Reqnroll, with the xUnit v3 integration (ARCH-001 section 8) |
| Real dependencies in acceptance tests | Testcontainers |
| HTTP simulators in acceptance tests | WireMock.Net, run with Testcontainers (section 4.12.4) |
| Controlling time | `FakeTimeProvider` from `Microsoft.Extensions.TimeProvider.Testing` |

1. Assertion and mocking libraries are not prescribed. Shouldly is suggested for assertions and NSubstitute for mocking. Whichever libraries are chosen SHOULD be used consistently within a repository, and their licences MUST permit commercial use without cost or be approved for purchase.
2. Mocking libraries MUST only be used in unit and integration tests. They MUST NOT be used in acceptance tests (ARCH-001 section 8.3).
3. Unit test methods MUST be named `{Behaviour}_{Scenario}_{ExpectedResult}`, for example `RecordEntryAsync_OverlapsExistingEntry_ReturnsConflictError`.
4. Each acceptance test run SHOULD start each container once and share it between tests. Tests MUST NOT depend on data created by other tests: each test MUST create the data it needs, or the database MUST be reset between tests.
5. Code coverage SHOULD be collected in CI and reported. This standard does not set a coverage threshold.

#### 4.9.2 Time

1. Code MUST obtain the current time from an injected `TimeProvider`. `DateTime.Now`, `DateTime.UtcNow` and `DateTimeOffset.UtcNow` MUST NOT be used directly.
2. Tests that depend on time MUST use `FakeTimeProvider` rather than waiting for real time to pass.

### 4.10 Build configuration

#### 4.10.1 Target framework and language

1. The minimum language version is C# 15, because ARCH-001 section 5.5 requires union types and closed hierarchies. Projects MUST target .NET 11 or later, which is the first release that provides C# 15.
2. Where a Long Term Support (LTS) release at or above the minimum is available, projects MUST target it. Until .NET 12 (LTS) is released, projects MUST target .NET 11.
3. Standard Term Support (STS) releases later than the current LTS release MUST NOT be targeted unless an ADR records the reason.
4. Projects MUST be moved to a supported release before their current release reaches end of support.
5. `LangVersion` MUST NOT be set. The default language version for the target framework MUST be used. `preview` and `latest` MUST NOT be used.
6. All projects in a solution MUST target the same framework.
7. The .NET SDK version MUST be pinned in a `global.json` file at the repository root, with `rollForward` set to `latestFeature`.
8. Projects MUST use the SDK-style project format, and solutions MUST use the `.slnx` format.

#### 4.10.2 Shared build properties

1. Build properties that apply to every project MUST be defined once, in a `Directory.Build.props` file at the repository root. Individual project files MUST NOT repeat or override them without a documented reason.
2. The following MUST be enabled for every project, including test projects:
   - Nullable reference types (`Nullable`).
   - Warnings treated as errors (`TreatWarningsAsErrors`).
   - The built-in .NET analyzers at the `latest-recommended` level (`AnalysisLevel`).
   - Code style enforcement during build (`EnforceCodeStyleInBuild`).
   - NuGet vulnerability auditing of direct and transitive packages (`NuGetAudit` and `NuGetAuditMode`).
   - Deterministic builds, with `ContinuousIntegrationBuild` enabled when building in CI.
3. `GenerateDocumentationFile` MUST be enabled, because the build requires it to report unnecessary `using` directives (IDE0005), and ASP.NET Core uses it to include XML documentation comments in the OpenAPI document. CS1591 (missing XML comment) MAY be suppressed.

Example `Directory.Build.props`:

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <NoWarn>$(NoWarn);CS1591</NoWarn>
    <NuGetAudit>true</NuGetAudit>
    <NuGetAuditMode>all</NuGetAuditMode>
    <NuGetAuditLevel>low</NuGetAuditLevel>
    <RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
    <Deterministic>true</Deterministic>
  </PropertyGroup>

  <PropertyGroup Condition="'$(CI)' == 'true' Or '$(TF_BUILD)' == 'true'">
    <ContinuousIntegrationBuild>true</ContinuousIntegrationBuild>
  </PropertyGroup>
</Project>
```

Example `global.json`:

```json
{
  "sdk": {
    "version": "11.0.100",
    "rollForward": "latestFeature"
  }
}
```

#### 4.10.3 Package management

1. Central package management MUST be used. Package versions MUST be defined in a `Directory.Packages.props` file at the repository root, and project files MUST NOT specify package versions.
2. Transitive pinning (`CentralPackageTransitivePinningEnabled`) SHOULD be enabled, so that vulnerable transitive packages can be upgraded centrally.
3. Package lock files SHOULD be enabled and committed, and CI builds SHOULD restore in locked mode.
4. A `nuget.config` file at the repository root MUST define the permitted package sources, and SHOULD use package source mapping so that each package can only be restored from its intended source.
5. Packages with known vulnerabilities MUST NOT be used. Because vulnerability warnings are treated as errors, a vulnerable package fails the build.
6. Prerelease packages MUST NOT be used in production code without an ADR.

Example `Directory.Packages.props`:

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
  </PropertyGroup>

  <ItemGroup>
    <PackageVersion Include="FluentValidation" Version="12.0.0" />
  </ItemGroup>
</Project>
```

#### 4.10.4 Code style and analyzers

1. Code style MUST be defined in a single `.editorconfig` file at the repository root.
2. The `.editorconfig` MUST enforce, as errors, the rules in this standard that have a corresponding code style rule, including:
   - File-scoped namespaces (IDE0161).
   - Braces for conditional statements and loops (IDE0011).
   - Unnecessary `using` directives (IDE0005).
   - Sealing internal types that are not inherited (CA1852).
3. Formatting MUST be verified in CI with `dotnet format --verify-no-changes`. A build with formatting differences MUST fail.
4. Third-party analyzers MAY be added where they enforce this standard. They MUST be added centrally, not per project.

Example `.editorconfig` entries:

```ini
[*.cs]
csharp_style_namespace_declarations = file_scoped:error
csharp_prefer_braces = true:error
dotnet_diagnostic.IDE0161.severity = error
dotnet_diagnostic.IDE0011.severity = error
dotnet_diagnostic.IDE0005.severity = error
dotnet_diagnostic.CA1852.severity = error
dotnet_diagnostic.IDE0007.severity = none
dotnet_diagnostic.IDE0008.severity = none
dotnet_diagnostic.IDE0021.severity = none
dotnet_diagnostic.IDE0022.severity = none
dotnet_diagnostic.IDE0023.severity = none
dotnet_diagnostic.IDE0024.severity = none
dotnet_diagnostic.IDE0025.severity = none
dotnet_diagnostic.IDE0026.severity = none
dotnet_diagnostic.IDE0027.severity = none
dotnet_diagnostic.IDE0053.severity = none
dotnet_diagnostic.IDE0061.severity = none
```

Section 4.4 permits either form for local variable types and for member bodies, so the rules that prefer one form MUST be turned off with `severity = none`. Setting a `csharp_style_*` preference does not do this, even at `silent` severity: the preference picks one form, and editors still mark the other with a hint. Leaving the preference unset is no better, because the default applies, for example block bodies for methods, which flags every expression-bodied method with IDE0022.

#### 4.10.5 Suppressions

1. Analyzer and compiler warnings MUST be fixed rather than suppressed.
2. Where a suppression is unavoidable, it MUST be as narrow as possible: a `SuppressMessage` attribute or `#pragma warning disable` around the affected code, not a project-wide `NoWarn`.
3. Every suppression MUST include a justification, using the `Justification` property of `SuppressMessage` or a comment next to the `#pragma`.
4. Project-wide `NoWarn` entries MUST NOT be added, except for CS1591 in `Directory.Build.props`.
5. `TreatWarningsAsErrors` MUST NOT be disabled for any project.

### 4.11 Observability

#### 4.11.1 General

1. Every Port MUST emit traces, metrics and logs using OpenTelemetry.
2. Telemetry MUST be exported using the OpenTelemetry Protocol (OTLP). The observability backend is not prescribed by this standard.
3. Exporter endpoints, sampling and other telemetry settings MUST be supplied through configuration, using the standard `OTEL_*` environment variables where they exist, and MUST NOT be hard-coded.
4. Telemetry MUST be configured once per Port, at startup, as part of the Port's composition (ARCH-001).
5. Every Port MUST identify itself with the `service.name`, `service.version` and `deployment.environment.name` resource attributes. Each Port of a Product MUST have its own `service.name`, for example `myproduct-api` and `myproduct-worker`.
6. Telemetry MUST NOT contain secrets, credentials or personal data (section 4.11.6).

#### 4.11.2 Logging

1. Code MUST log through `ILogger<T>` from `Microsoft.Extensions.Logging`. Third-party logging APIs, such as Serilog's `Log` class, MUST NOT be used in code.
2. Logs MUST be exported through the OpenTelemetry logging provider.
3. Log messages MUST be defined with the `[LoggerMessage]` source generator. `ILogger` extension methods such as `LogInformation` MUST NOT be called directly.
4. Log messages MUST use message templates with named placeholders. String interpolation and concatenation MUST NOT be used to build log messages.
5. Log levels MUST be used as follows:

| Level | Use |
|---|---|
| `Trace`, `Debug` | Diagnostic detail for development. MUST NOT be enabled in production by default. |
| `Information` | Significant events in the normal operation of the Product, such as a resource being created. |
| `Warning` | Unexpected situations that were handled and did not cause the operation to fail. |
| `Error` | Failures of the current operation that need investigation. |
| `Critical` | Failures that leave the Port unable to continue serving requests. |

6. Expected business failures, such as Product errors (ARCH-001 section 5.5), MUST NOT be logged at `Error` or `Critical`.
7. An exception MUST be logged once, where it is handled, and not logged again as it propagates.

Example:

```csharp
internal static partial class CustomerLogMessages
{
    [LoggerMessage(Level = LogLevel.Information, Message = "Customer {CustomerId} created")]
    internal static partial void CustomerCreated(this ILogger logger, Guid customerId);
}
```

The `[LoggerMessage]` source generator requires a static partial method, so it is exempt from the extension block preference in section 4.5.

#### 4.11.3 Tracing

1. Traces MUST use W3C Trace Context (`traceparent` and `tracestate`) for propagation across process boundaries.
2. Custom correlation identifiers and headers, such as `X-Correlation-ID`, MUST NOT be introduced. The trace identifier is the correlation identifier.
3. Ports MUST enable the instrumentation for the frameworks they use, including ASP.NET Core, `HttpClient` and data access.
4. Messages published to queues MUST carry the trace context, and consumers MUST continue the trace from it, so that work processed by a Worker Port appears in the same trace as the request that caused it.
5. Product code MAY create spans for significant operations using `System.Diagnostics.ActivitySource`. Spans MUST NOT be created for every method.
6. Each project that creates spans MUST use a single `ActivitySource` named after the project, for example `MyProduct.Product`.
7. Baggage MAY be used to propagate context, but MUST NOT contain personal or sensitive data.
8. Sampling MUST be parent-based, so that a trace is either sampled in every Port it passes through or in none of them.

#### 4.11.4 Metrics

1. Ports MUST enable the built-in metrics for the frameworks they use, including ASP.NET Core, `HttpClient` and the .NET runtime.
2. Product code MAY record business metrics using `System.Diagnostics.Metrics`. Meters MUST be created through `IMeterFactory`, and each project MUST use a single meter named after the project.
3. Metric names MUST follow the OpenTelemetry semantic conventions: lowercase, dot-separated, prefixed with the Product name, for example `myproduct.orders.created`. Units MUST be specified.
4. Metric attributes MUST have low cardinality. Identifiers, such as customer or order identifiers, MUST NOT be used as metric attributes.

#### 4.11.5 Product independence

1. The Product MAY use `ILogger<T>`, `ActivitySource` and `IMeterFactory`, because they are part of .NET and not specific to a Port.
2. The Product MUST NOT reference OpenTelemetry packages. OpenTelemetry configuration and exporters belong to the Ports.

#### 4.11.6 Sensitive data

1. Logs, span attributes, metric attributes and baggage MUST NOT contain secrets, credentials, tokens or personal data.
2. Request and response bodies MUST NOT be logged or recorded on spans.
3. Where personal data might reach telemetry, the `Microsoft.Extensions.Compliance.Redaction` data classification and redaction features SHOULD be used.

#### 4.11.7 Configuration

Example of Port telemetry configuration:

```csharp
builder.Services
    .AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddService(TelemetryConstants.ServiceName))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSource(ProductTelemetryConstants.SourceName))
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter(ProductTelemetryConstants.MeterName))
    .WithLogging()
    .UseOtlpExporter();
```

Some OpenTelemetry instrumentation packages, including those for data access, are published as prerelease versions. Using them requires an ADR (section 4.10.3).

### 4.12 Outbound HTTP calls

#### 4.12.1 Clients

1. Outbound HTTP calls MUST use `HttpClient` instances created by `IHttpClientFactory`.
2. `HttpClient` MUST NOT be created with `new`, and MUST NOT be held in a static field.
3. Typed clients SHOULD be used. Each external service SHOULD have one typed client.
4. Typed clients MUST NOT be injected into singleton services, because the singleton would hold the `HttpClient` indefinitely and stop it receiving DNS changes.
5. Where the Product depends on an external service, it MUST depend on an interface that represents that service, for example `IPaymentGateway`. The typed client that implements it MAY be in the Product, because `HttpClient` is part of .NET and not specific to a Port.
6. Typed clients MUST be registered in the consuming Port, in the feature-level extension block of the feature that uses them (ARCH-001).
7. Base addresses, timeouts and resilience settings MUST be supplied through configuration and MUST NOT be hard-coded.
8. Authentication to external services MUST be applied by a `DelegatingHandler` or the client's credential mechanism, not added to individual requests.
9. Responses from external services MUST be deserialised into contracts owned by the client. External service contracts MUST NOT be exposed through the Product's own contracts.

#### 4.12.2 Resilience

1. Every typed or named client MUST have a resilience pipeline, added with `AddStandardResilienceHandler` from `Microsoft.Extensions.Http.Resilience`.
2. A client MUST have exactly one resilience pipeline. Pipelines MUST NOT be stacked, for example by adding one through `ConfigureHttpClientDefaults` and another on the client.
3. Retries MUST be disabled for unsafe HTTP methods (`POST`, `PATCH`) with `DisableForUnsafeHttpMethods`, because retrying them can apply a change twice.
4. A `POST` MAY be retried only when it carries an `Idempotency-Key` header and the external service is documented as supporting it.
5. Retries MUST use exponential backoff with jitter and MUST respect the `Retry-After` header. The standard resilience handler does both by default.
6. Each client MUST set explicit attempt and total timeouts suited to the external service, rather than relying on the defaults.
7. Where a call is made while handling an inbound request, its total timeout MUST be shorter than the time the Port allows for that request.
8. `HttpClient.Timeout` MUST NOT be set lower than the resilience pipeline's total timeout.
9. The `CancellationToken` of the operation MUST be passed to every outbound call (section 4.8).

#### 4.12.3 Failures

1. Every response status code MUST be handled explicitly. `EnsureSuccessStatusCode` MUST NOT be used where a non-success status has a meaning the caller needs to act on, for example a `404` from the external service.
2. Failures that have a business meaning MUST be translated into Product errors.
3. Failures that remain after the resilience pipeline has been exhausted, including timeouts and an open circuit breaker, MUST be treated as unexpected failures and handled by centralised error capture.

#### 4.12.4 Logging and testing

1. The `System.Net.Http.HttpClient` log categories SHOULD be set to `Warning` in configuration, because `IHttpClientFactory` logs every request at `Information` and the same information is recorded in traces (section 4.11).
2. Integration tests MUST mock the interface that represents the external service (ARCH-001).
3. Acceptance tests MUST exercise the real typed client, resilience pipeline and serialisation. Where the real external service cannot be run in a container, an HTTP simulator such as WireMock.Net MUST be run with Testcontainers in its place (ARCH-001 section 8.3).

Example of a typed client in the Product:

```csharp
namespace MyProduct.Product.Features.Payments;

public interface IPaymentGateway
{
    Task<PaymentOutcome> ChargeAsync(PaymentRequest paymentRequest, CancellationToken cancellationToken);
}

public sealed class PaymentGatewayClient(HttpClient httpClient) : IPaymentGateway
{
    public async Task<PaymentOutcome> ChargeAsync(PaymentRequest paymentRequest, CancellationToken cancellationToken)
    {
        // Sends the request and translates the response into a PaymentOutcome.
    }
}
```

Example of its registration in a Port's feature-level extension block:

```csharp
builder.Services
    .AddHttpClient<IPaymentGateway, PaymentGatewayClient>((serviceProvider, httpClient) =>
    {
        var paymentGatewayOptions = serviceProvider.GetRequiredService<IOptions<PaymentGatewayOptions>>().Value;
        httpClient.BaseAddress = paymentGatewayOptions.BaseAddress;
    })
    .AddStandardResilienceHandler(resilienceOptions =>
    {
        resilienceOptions.Retry.DisableForUnsafeHttpMethods();
        resilienceOptions.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2);
        resilienceOptions.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(6);
    });
```

Resolving options inside a registration callback is part of composition, and is not the service locator pattern prohibited by section 4.7. In production code, the timeout values in this example MUST come from configuration (rule 4.12.1.7).

### 4.13 Hosting and lifetime

#### 4.13.1 Service lifetimes

1. `DbContext` MUST be registered with a scoped lifetime. `AddDbContextPool` MAY be used.
2. A `DbContext` MUST NOT be used by more than one operation at the same time. Operations MUST NOT run queries on the same `DbContext` in parallel.
3. Each request, command, tool call or message MUST run in its own dependency injection scope, so that it has its own `DbContext`. ASP.NET Core creates this scope for each HTTP request.
4. Hosted services and other singletons that process work MUST create a scope for each unit of work with `IServiceScopeFactory`, and MUST resolve the feature service, or the `DbContext` for operations without business rules, from that scope. This is part of composition, and is not the service locator pattern prohibited by section 4.7.
5. Singletons MUST NOT depend on scoped or transient services. `ValidateScopes` and `ValidateOnBuild` MUST be enabled in every environment.

#### 4.13.2 Graceful shutdown

1. Ports MUST shut down gracefully when the host sends a stop signal (`SIGTERM`).
2. `HostOptions.ShutdownTimeout` MUST be longer than the longest time the Port allows for a single unit of work, such as the API request timeout, so that in-flight work can complete.
3. Hosted services MUST observe the `stoppingToken` and stop taking new work when it is cancelled.
4. Workers MUST acknowledge a message only after its work has completed, so that a message being processed during shutdown is delivered again rather than lost.
5. Readiness checks MUST report not ready once shutdown has started, so that no new work is routed to the instance.

## 5. Prohibited practices

The following are not permitted:

- Increasing production visibility solely for testing.
- Using `InternalsVisibleTo` to expose implementation to tests.
- Using reflection to test private implementation details.
- Using meaningless or single-character variable names where meaningful names are possible.
- Using generic names such as `mock`, `service`, `result` or `temp` when a more descriptive name is appropriate.
- Scattering repeated or semantically significant string literals throughout the codebase.
- Collecting constants or settings for every feature into project-wide `Constants` or `Settings` folders or classes.
- Using static extension methods where an extension block is appropriate.
- Creating interfaces or abstractions without a genuine design requirement.
- Using inheritance where composition is more appropriate.
- Using enums in public models or interfaces.
- Writing conversions between a fixed set of values and another representation inline where they are used.
- Introducing service locator patterns.
- Blocking on asynchronous operations unnecessarily.
- Targeting a release earlier than .NET 11, targeting an STS release later than the current LTS release without an ADR, or setting `LangVersion`.
- Specifying package versions in project files.
- Disabling `TreatWarningsAsErrors`, or suppressing warnings project-wide.
- Suppressing analyzer warnings without a justification.
- Using packages with known vulnerabilities.
- Logging through a third-party logging API instead of `ILogger<T>`.
- Calling `ILogger` extension methods directly instead of using `[LoggerMessage]`.
- Building log messages with string interpolation or concatenation.
- Logging expected business failures at `Error` or `Critical`.
- Introducing custom correlation identifiers or headers instead of W3C Trace Context.
- Using identifiers as metric attributes.
- Recording secrets, credentials, personal data, or request and response bodies in telemetry.
- Referencing OpenTelemetry packages from the Product.
- Creating `HttpClient` with `new`, holding it in a static field, or injecting a typed client into a singleton.
- Making outbound HTTP calls without a resilience pipeline, or stacking resilience pipelines.
- Retrying `POST` or `PATCH` requests without an idempotency key the external service supports.
- Exposing external service contracts through the Product's own contracts.
- Introducing tools other than those required in section 4.9.1 without an ADR.
- Using mocking libraries in acceptance tests.
- Reading the current time directly instead of through `TimeProvider`.
- Sharing a `DbContext` between concurrent operations, or depending on scoped services from singletons.
- Acknowledging a message before its work has completed.

## 6. Exceptions

Exceptions to these standards MUST be justified by a technical requirement.

Exceptions SHOULD be documented alongside the relevant implementation or in an appropriate ADR where the decision has wider architectural implications.

Framework-mandated naming or signatures MAY be retained where they cannot reasonably be changed.

### Language and framework compatibility

New projects MUST use the target framework and language version defined in section 4.10.1.

Where an existing project has not yet moved to that baseline and a standard relies on a language feature that is not available in the project's C# version, the closest appropriate supported implementation MUST be used. The newer language feature MUST be adopted when the project moves to the baseline.

## 7. Compliance

All new code MUST comply with this standard.

Code reviews SHOULD check compliance, particularly around naming, visibility, class design, extension blocks, constants, dependency management and testability.

Automated analyzers and formatting tools MUST enforce requirements where a corresponding rule exists (section 4.10.4).

## 8. Related documents

- ARCH-001 — .NET Product Architecture Standard

## 9. Change history

| Version | Change |
|---|---|
| 1.0 | Initial coding standards |
| 1.1 | Added mandatory descriptive naming requirements covering production code, tests, mocks and injected dependencies |
| 1.2 | Added extension block preferences and mandatory use of named constants for repeated or semantically significant strings |
| 1.3 | Replaced repository-based naming example with an external dependency example, consistent with ARCH-001 |
| 1.4 | Added build configuration baseline: LTS target framework, shared build properties, central package management, vulnerability auditing, code style enforcement and suppression rules |
| 1.5 | Added observability: OpenTelemetry traces, metrics and logs; `ILogger` with `[LoggerMessage]`; log levels; W3C Trace Context in place of custom correlation identifiers; metric naming and cardinality; sensitive data rules |
| 1.6 | Added outbound HTTP calls: `IHttpClientFactory` typed clients, standard resilience pipeline, retry restrictions for unsafe methods, timeouts, failure handling and testing |
| 1.7 | Added test tooling (xUnit v3, Reqnroll, Testcontainers, WireMock.Net; Shouldly and NSubstitute suggested), `TimeProvider`, service lifetimes and graceful shutdown |
| 1.8 | Set C# 15 (.NET 11) as the minimum language and framework version, to support union types and closed hierarchies |
| 1.9 | Required framework and library constants, such as `MediaTypeNames` and `HeaderNames`, to be used instead of redefining them; named the Product project `MyProduct.Product` in examples |
| 1.10 | Required constants to be placed with the feature or functionality that owns them, and prohibited project-wide `Constants` folders and catch-all constants classes |
| 1.11 | Allowed `var` in place of an explicit type for any local variable; reviews and analyzers must not require explicit types; added `var` preferences to the example `.editorconfig` |
| 1.12 | Required a feature's constants classes to be placed in a `Constants` folder beneath the feature folder |
| 1.13 | Aligned with ARCH-001 feature services: hosted services resolve the feature service or `DbContext` per unit of work; updated the test naming example |
| 1.14 | Required members of non-public types to be declared `internal` or narrower, and listed the framework requirements that permit `public`; declared the logging example method `internal` |
| 1.15 | Allowed either expression-bodied or block-bodied members; turned off the `var` and expression-body rules (IDE0007, IDE0008, IDE0021–IDE0027, IDE0053, IDE0061) in the example `.editorconfig`, because a `silent` preference still marks the other form |
| 1.16 | Prohibited enums in public models and interfaces; fixed sets of values use enumeration classes or closed hierarchies, with conversions written once as implicit conversion operators or mappers |

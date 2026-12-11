# Reservoir Devs Engineering Standards

Mandatory standards for building .NET products. The documents are written
for engineers and for coding assistants, and are structured for RAG
indexing and retrieval through MCP.

## Documents

| ID | Document | Covers |
|---|---|---|
| ARCH-001 | [.NET Product Architecture Standard](architecture-standard.md) | Product and Port model, project naming, solution and feature organisation, placement of supporting types, feature services, result and error types, data access, test categories |
| CODE-001 | [.NET Coding Standards](coding-standard.md) | C# conventions, constants, testing and test tooling, build configuration, observability, outbound HTTP calls, hosting and lifetimes |
| API-001 | [.NET API Coding Standard](api-coding-standard.md) | HTTP API Ports: feature organisation, route and endpoint-name constants, HTTP semantics, identifiers, PATCH, idempotent methods, long-running operations, contracts, JSON, collections, validation, error mapping, OpenAPI, security, operations, API testing, adoption of optional standards |
| SQL-001 | [SQL Server Database Standard](sql-server-standard.md) | Schema design, object files and folders, identifiers, SQL formatting, data types, constraints, indexing, stored procedures, concurrency, security, deployment, database testing |

### Optional API standards

These standards apply to a system's HTTP API Ports only when the system
adopts them. API-001 section 8 defines how a system adopts one.

| ID | Document | Covers |
|---|---|---|
| API-002 | [HTTP API Authentication and Authorisation Standard](api-authentication-standard.md) | OAuth 2.0 / JWT bearer authentication, authorisation policies, caller identity, OpenAPI security, auth testing |
| API-003 | [HTTP API Pagination Standard](api-pagination-standard.md) | Cursor and offset pagination, page contract, page size, protected cursors, keyset implementation, pagination testing |
| API-004 | [HTTP API Versioning Standard](api-versioning-standard.md) | Versioning strategy, breaking changes, version route constants, `Asp.Versioning` implementation, deprecation and retirement, versioning testing |
| API-005 | [HTTP API Concurrency and ETag Standard](api-etag-standard.md) | Datastore version handling, ETags, conditional writes and reads, `412`/`428`/`304`, datastore implementation, concurrency testing |
| API-006 | [HTTP API Idempotency Key Standard](api-idempotency-standard.md) | `Idempotency-Key` for `POST`, replay, in-progress and key-reuse responses, durable storage, scoping, idempotency testing |

All documents are `approved` and `mandatory`; the optional API standards
are mandatory once a system adopts them. Each document's front matter
records its current version, and its change history section records what
changed in each version.

## How the documents relate

```text
ARCH-001  Architecture: what a Product and its Ports are
   |
   +-- CODE-001  Coding: how all C# code is written and built
   |
   +-- API-001   HTTP API Ports: applies on top of ARCH-001 and CODE-001
   |     |
   |     +-- API-002  Authentication and authorisation  (optional)
   |     +-- API-003  Pagination                        (optional)
   |     +-- API-004  Versioning                        (optional)
   |     +-- API-005  Concurrency and ETags             (optional)
   |     +-- API-006  Idempotency keys                  (optional)
   |
   +-- SQL-001   SQL Server: applies wherever SQL Server is the datastore
```

- ARCH-001 defines the Product, its Ports, and the contract between them,
  including feature services and the `Result` and `Error` types. Every
  Port follows it.
- CODE-001 applies to every C# project: Product, Ports and tests.
- API-001 applies only to HTTP API Ports. It adds to ARCH-001 and CODE-001
  and does not replace them.
- API-002 to API-006 apply only to HTTP API Ports of systems that adopt
  them. Each adds to API-001, and API-001 states which of its rules change
  when one is adopted.
- SQL-001 applies to products that use SQL Server.

Where a Port-specific standard such as API-001 defines how to handle a
Product concept, for example mapping error kinds to HTTP status codes, the
concept itself is defined in ARCH-001.

## Baseline

- **Language and framework:** C# 15 on .NET 11 or later. Projects move to
  .NET 12 when it is released as an LTS release (CODE-001 section 4.10.1).
- **Required tools:** xUnit v3, Reqnroll, Testcontainers and WireMock.Net
  for testing; OpenTelemetry for observability; FluentValidation for API
  request validation; `Microsoft.Extensions.Http.Resilience` for outbound
  HTTP calls.
- **Required where an optional standard is adopted:**
  `Microsoft.AspNetCore.Authentication.JwtBearer` or
  `Microsoft.Identity.Web` (API-002); `Asp.Versioning.Http` (API-004).
- **Suggested tools:** Shouldly for assertions and NSubstitute for mocking.

## Solution conventions

These conventions shape every solution. The rules and their reasons are in
the documents named.

- **Project names:** the Product project is `{ProductName}.Product`, with
  a matching root namespace. Each Port is `{ProductName}.{PortType}`, for
  example `MyProduct.Api`. Test projects are `{ProductName}.UnitTests`,
  `{ProductName}.IntegrationTests` and `{ProductName}.AcceptanceTests`
  (ARCH-001 sections 4.1 and 8.4).
- **Features own their supporting types:** constants, settings classes,
  authorisation policies, error codes and log messages live in the folder
  of the feature that owns them, with its constants classes in a
  `Constants` subfolder. Types shared by several features live
  with the shared infrastructure that gives them meaning, for example
  `Infrastructure/Versioning/`. Project-wide `Constants` or `Settings`
  folders are not used (ARCH-001 section 4.4, CODE-001 section 4.6,
  API-001 sections 4.2 and 5.3, API-002 section 5).
- **Framework constants first:** where .NET or a referenced library
  already defines a constant, such as `MediaTypeNames.Application.Json`,
  `HeaderNames.IfMatch`, `HttpMethods.Query` or
  `JwtRegisteredClaimNames.Sub`, it is used instead of a project constant
  (CODE-001 section 4.6).

## Example

[`Example/`](Example/README.md) is a small shopping API built to these
standards: a Product, an HTTP API Port, a DACPAC database project, and
unit, integration and acceptance tests. Use it to see how the rules fit
together, and to check that they can be followed as written. Where the
sample departs from a standard, its README records the departure and the
reason.

## Normative language

Rules use **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY**.
ARCH-001 uses the same terms in lower case.

- **MUST / MUST NOT:** mandatory.
- **SHOULD / SHOULD NOT:** expected practice unless there is a justified
  reason to deviate.
- **MAY:** optional.

## Exceptions

A deviation from a mandatory rule needs a technical justification.
Deviations with wider architectural impact are recorded in an
Architecture Decision Record (ADR). Several rules require an ADR
explicitly, for example targeting an STS .NET release later than the
current LTS release, or using a prerelease package.

## Adding or changing documents

1. Give each document a stable, unique ID, such as `ARCH-002` or
   `ADR-001`. Never reuse an ID.
2. Keep each document focused on one subject.
3. Put rules and their reasons in the document itself, not only in links
   to other documents. Do not assume the RAG system will retrieve linked
   documents.
4. Use descriptive headings and self-contained, numbered rules, so that a
   retrieved section makes sense on its own.
5. List related document IDs in the front matter `related` field and in
   the related documents section.
6. When a document changes, increase its `version` and add a row to its
   change history.
7. Keep a single source for each rule. If a rule applies to more than one
   Port, put it in ARCH-001 or CODE-001 and refer to it from the
   Port-specific standard.
8. Mark superseded or retired documents explicitly. Do not delete
   documents that explain historical decisions.
9. Do not include secrets, credentials, personal data or
   environment-specific connection strings.

### Front matter values

Use these values so that front matter stays consistent across the
repository.

| Field | Values in use |
|---|---|
| `status` | `draft`, `proposed`, `approved`, `deprecated`, `superseded`, `retired` |
| `authority` | `mandatory`, `recommended`, `informational`, `historical` |
| `category` | `architecture-standard`, `coding-standard`, `database-standard`, `architecture-decision`, `implementation-guide`, `reference-implementation` |

## Chunking recommendation

When indexing, preserve the heading hierarchy, and include the document
title, ID, version, status, authority and heading path as chunk metadata
or as a contextual prefix. Keep code examples in the same chunk as the
rules that explain them.

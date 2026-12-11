---
title: "HTTP API Pagination Standard"
id: API-003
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
  - pagination
  - cursors
  - keyset-pagination
related:
  - API-001
  - ARCH-001
  - SQL-001
---

# API-003 — HTTP API Pagination Standard

## 1. Purpose

Define how HTTP API Ports return collections one page at a time.

## 2. Scope

This standard is optional. It applies only to HTTP API Ports of systems that adopt it. A system adopts it by recording the adoption as defined in API-001 section 8.

Where it is adopted, it applies alongside API-001 — .NET API Coding Standard, and all of its rules are mandatory. It extends the collection contract, sorting and filtering rules in API-001 section 6.5.

## 3. Normative language

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are used as normative requirements.

- **MUST / MUST NOT**: Mandatory requirements.
- **SHOULD / SHOULD NOT**: Expected practice unless there is a justified reason to deviate.
- **MAY**: Optional practice.

## 4. General

1. Every endpoint that returns a collection MUST be paginated. Unbounded collections MUST NOT be returned.
2. Cursor-based pagination MUST be used by default.
3. Offset-based pagination MAY be used only where consumers need to jump to a specific page and the collection is known to remain small. It MUST then use `page` (starting at 1) and `pageSize` parameters, and the reason MUST be documented.
4. A collection endpoint MUST use one pagination method. Cursor and offset parameters MUST NOT both be accepted by the same endpoint.
5. An empty collection MUST return `200 OK` with an empty `items` array and a `nextCursor` of `null`.

## 5. Page contract

1. Collection responses MUST use the collection contract defined in API-001 section 6.5.1, with the following property added:
   - `nextCursor`: an opaque cursor for the next page, or `null` when there are no more items.
2. A total count MUST NOT be included by default. A `totalCount` property MAY be included where there is a documented consumer requirement and it can be calculated efficiently.
3. Offset-paginated responses MUST use the same contract, replacing `nextCursor` with `page` and `hasMore`.

Example:

```text
GET /customers?status=active&sort=name&pageSize=25
```

```json
{
  "items": [
    { "customerId": "7f1c2e9a-3b4d-4e5f-8a6b-1c2d3e4f5a6b", "name": "Ada Lovelace", "status": "active" }
  ],
  "nextCursor": "CfDJ8N3q..."
}
```

```text
GET /customers?status=active&sort=name&pageSize=25&cursor=CfDJ8N3q...
```

## 6. Page size

1. Page size MUST be requested with the `pageSize` parameter.
2. Each collection endpoint MUST define a default and a maximum page size, and MUST document both.
3. The default page size SHOULD be 25 and the maximum SHOULD NOT exceed 100.
4. A `pageSize` less than 1 or greater than the maximum MUST be rejected with `400 Bad Request`. It MUST NOT be silently adjusted.

## 7. Cursors

1. Cursors MUST be opaque to consumers. The API documentation MUST state that consumers must not parse or construct them.
2. Cursors MUST be protected using ASP.NET Core Data Protection so that they cannot be read or altered by consumers. Cursors MUST NOT expose internal identifiers (API-001 section 5.2.1).
3. The Data Protection key ring MUST be shared across all instances of the API, so that a cursor issued by one instance is accepted by every other.
4. A cursor MUST record the filter and sort parameters it was issued for. A request whose cursor does not match its filter and sort parameters MUST be rejected with `400 Bad Request`.
5. A cursor that cannot be decrypted, has been altered or has expired MUST be rejected with `400 Bad Request`.
6. Cursors MAY expire. Where they do, the lifetime MUST be documented.
7. Cursor protection and decoding are API concerns. The API MUST pass the Product a position value defined by the Product, and MUST NOT pass cursor strings to the Product.

## 8. Ordering

1. Ordering MUST be deterministic. The Product MUST add a unique tie-breaker, such as the internal primary key, as the final sort key, so that items are not repeated or skipped between pages.
2. Sortable properties MUST be supported by indexes that allow keyset pagination on the sort keys (SQL-001 section 9).

## 9. QUERY requests

QUERY requests to collection endpoints (API-001 section 5.1) MUST carry `pageSize` and `cursor` in the request body alongside the criteria and `sort`, and MUST return the same page contract.

## 10. Implementation

1. Cursor-based pagination MUST be implemented as keyset pagination in the datastore: each page is selected by comparing the sort keys with the values of the last item on the previous page.
2. `Skip`, `OFFSET` or equivalent MUST NOT be used to implement cursor-based pagination.
3. The datastore query SHOULD request one item more than the page size, to determine whether another page exists without a separate count query.
4. The page contract, page size validation, and cursor protection MUST be implemented once, in the API Port, as shared API infrastructure.
5. Page size and other paging parameters MUST be validated with FluentValidation (API-001 section 7).

## 11. Testing

Pagination MUST be tested for every collection endpoint, including:

1. Following `nextCursor` to the end returns every item exactly once.
2. An empty collection returns `200 OK` with an empty `items` array and a `null` `nextCursor`.
3. A `pageSize` outside the allowed range returns `400`.
4. A cursor that has been altered, or that is used with different filter or sort parameters, returns `400`.
5. Items with equal sort values are neither repeated nor skipped across pages.

## 12. Prohibited practices

The following are not permitted:

- Returning unbounded collections.
- Silently adjusting a requested page size.
- Using `Skip` or `OFFSET` for cursor-based pagination.
- Accepting both cursor and offset parameters on one endpoint.
- Exposing internal identifiers in cursors, or passing cursor strings to the Product.

## 13. Exceptions

Exceptions to this standard MUST be justified by a technical requirement and SHOULD be recorded in an ADR.

## 14. Compliance

All HTTP API Ports of systems that adopt this standard MUST comply with it.

## 15. Related documents

- API-001 — .NET API Coding Standard
- ARCH-001 — .NET Product Architecture Standard
- SQL-001 — SQL Server Database Standard

## 16. Change history

| Version | Change |
|---|---|
| 1.0 | Moved pagination out of API-001 (section 6.5) into an optional standard |

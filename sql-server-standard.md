---
title: "SQL Server Database Standard"
id: SQL-001
category: database-standard
domain: Data
technology:
  - Microsoft SQL Server
  - T-SQL
status: approved
authority: mandatory
version: 1.3
owner: Engineering
created: 2026-12-08
last-reviewed: 2026-12-09
applies-to:
  - .NET products using Microsoft SQL Server
tags:
  - sql-server
  - t-sql
  - database-design
  - stored-procedures
  - indexing
  - concurrency
  - data-access
related:
  - ARCH-001
  - CODE-001
  - API-001
---

# SQL-001 — SQL Server Database Standard

## 1. Purpose

Define mandatory conventions for designing, implementing and maintaining Microsoft SQL Server databases.

The standard establishes consistent approaches to database structure, primary keys, identifiers, SQL formatting, stored procedures, indexing, data integrity, concurrency, performance and deployment.

The objectives are to produce databases that are understandable, maintainable, performant and suitable for long-term evolution.

## 2. Scope

This standard applies to:

- SQL Server databases
- Database schemas and tables
- Views and functions
- Stored procedures
- Indexes and constraints
- Database deployment scripts
- SQL-based data access
- Database integration with .NET applications

It applies alongside:

- ARCH-001 — .NET Product Architecture Standard
- CODE-001 — .NET Coding Standards
- API-001 — .NET API Coding Standard

## 3. Normative language

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are used as normative requirements.

- **MUST / MUST NOT**: Mandatory requirements.
- **SHOULD / SHOULD NOT**: Expected practice unless there is a justified reason to deviate.
- **MAY**: Optional practice.

## 4. Database design

### 4.1 General principles

1. Database structures MUST be designed around the data they represent and the operations performed against them.
2. Tables MUST represent clearly defined entities or concepts.
3. Tables MUST have an explicit primary key.
4. Relationships MUST be represented through appropriate foreign key constraints.
5. Data integrity MUST be enforced at the database level wherever practical.
6. Database design MUST avoid unnecessary complexity and duplication.
7. Database structures SHOULD support predictable query performance and future evolution.
8. Database-specific implementation details MUST NOT unnecessarily leak into external application contracts.

### 4.2 Schemas

1. Database objects MUST be organised into meaningful schemas.
2. The `dbo` schema SHOULD NOT be used as the default location for all application objects.
3. Schema names SHOULD reflect logical ownership or functional areas.
4. Application objects SHOULD be grouped consistently.
5. Schema ownership and permissions MUST be considered as part of database security.

Example:

```sql
CREATE SCHEMA Customer;
GO

CREATE SCHEMA Sales;
GO

CREATE SCHEMA Reference;
GO
```

### 4.3 Naming conventions

1. Database objects MUST have descriptive names.
2. Table names MUST use singular nouns.
3. Column names MUST clearly describe their meaning.
4. Primary key columns MUST use the name `Id`.
5. Foreign key columns MUST use the referenced entity name followed by `Id`.
6. Unique external identifier columns MUST use the name `ExternalId`, unless a more specific name is justified.
7. Constraint and index names MUST be descriptive and consistent.
8. Abbreviations SHOULD be avoided unless they are well established and unambiguous.
9. Reserved words MUST NOT be used as object or column names.
10. Object names MUST NOT depend on quoted identifiers or special characters to be valid.

Suggested naming patterns:

| Object | Naming convention |
|---|---|
| Table | `Customer` |
| Primary key | `Id` |
| Foreign key | `CustomerId` |
| External identifier | `ExternalId` |
| Unique constraint | `UQ_Customer_ExternalId` |
| Foreign key constraint | `FK_Order_Customer` |
| Non-clustered index | `IX_Customer_Email` |
| Stored procedure | `GetCustomerById` |
| View | `CustomerSummary` |
| Default constraint | `DF_Customer_IsActive` |
| Check constraint | `CK_Customer_Status` |

### 4.4 Object files and folders

Where the database schema is maintained as SQL source files, for example in a SQL Database Project (section 14), each object is kept in its own file so that it can be found by name, reviewed on its own, and changed without editing the table it belongs to.

1. Each database object MUST be defined in its own file, named after the object, for example `PK_Customer.sql`.
2. Files MUST be organised into a folder for each schema, with a subfolder for each kind of object, as shown below.
3. A `CREATE TABLE` statement MUST define only the table's columns: their names, data types, nullability, `IDENTITY` and computed column definitions.
4. Primary keys, foreign keys, unique constraints, check constraints, default constraints and indexes MUST NOT be declared inside `CREATE TABLE`. Each MUST be defined in its own file, with `ALTER TABLE ... ADD CONSTRAINT` or `CREATE INDEX`.
5. Keys, constraints and indexes MUST be placed in the folder of the schema that contains the table they are defined on. A foreign key belongs to the referencing table, for example `Sales/Keys/FK_Order_Customer.sql`.
6. A comment explaining why a key, constraint or index exists SHOULD be placed in its own file, next to its definition.

| Folder | Contains | Example file |
|---|---|---|
| `{Schema}/` | The `CREATE SCHEMA` statement | `Customer/Customer.sql` |
| `{Schema}/Tables/` | `CREATE TABLE` statements, columns only | `Customer/Tables/Customer.sql` |
| `{Schema}/Keys/` | Primary keys and foreign keys | `Customer/Keys/PK_Customer.sql` |
| `{Schema}/Constraints/` | Unique, check and default constraints | `Customer/Constraints/UQ_Customer_ExternalId.sql` |
| `{Schema}/Indexes/` | Indexes, including unique and filtered indexes | `Customer/Indexes/IX_Customer_Email.sql` |
| `{Schema}/Views/` | Views | `Customer/Views/CustomerSummary.sql` |
| `{Schema}/StoredProcedures/` | Stored procedures | `Customer/StoredProcedures/GetCustomerByExternalId.sql` |
| `{Schema}/Functions/` | Functions | `Customer/Functions/FormatCustomerName.sql` |

Subfolders that would be empty are not created.

Example:

```text
MyProduct.Database/
|
+-- Customer/
|   +-- Customer.sql
|   +-- Tables/
|   |   +-- Customer.sql
|   +-- Keys/
|   |   +-- PK_Customer.sql
|   +-- Constraints/
|   |   +-- DF_Customer_CreatedUtc.sql
|   |   +-- UQ_Customer_ExternalId.sql
|   +-- Indexes/
|       +-- IX_Customer_Email.sql
|
+-- Sales/
    +-- Sales.sql
    +-- Tables/
    |   +-- Order.sql
    +-- Keys/
        +-- PK_Order.sql
        +-- FK_Order_Customer.sql
```

```sql
-- Customer/Tables/Customer.sql
CREATE TABLE Customer.Customer
(
    Id BIGINT IDENTITY(1, 1) NOT NULL
    , ExternalId UNIQUEIDENTIFIER NOT NULL
    , Email NVARCHAR(320) NOT NULL
    , CreatedUtc DATETIME2(3) NOT NULL
);
```

```sql
-- Customer/Keys/PK_Customer.sql
ALTER TABLE Customer.Customer
    ADD CONSTRAINT PK_Customer
        PRIMARY KEY CLUSTERED (Id);
```

```sql
-- Customer/Constraints/DF_Customer_CreatedUtc.sql
ALTER TABLE Customer.Customer
    ADD CONSTRAINT DF_Customer_CreatedUtc
        DEFAULT SYSUTCDATETIME() FOR CreatedUtc;
```

```sql
-- Customer/Indexes/IX_Customer_Email.sql
CREATE NONCLUSTERED INDEX IX_Customer_Email
    ON Customer.Customer (Email);
```

```sql
-- Sales/Keys/FK_Order_Customer.sql
ALTER TABLE Sales.[Order]
    ADD CONSTRAINT FK_Order_Customer
        FOREIGN KEY (CustomerId)
        REFERENCES Customer.Customer (Id);
```

## 5. Primary keys and identifiers

### 5.1 Numeric primary keys

1. Every application table MUST have a numeric primary key.
2. Numeric primary keys MUST be used as internal database references.
3. `BIGINT` SHOULD be the default numeric primary key type.
4. `INT` MAY be used where expected data volumes and growth make it appropriate.
5. Numeric primary keys SHOULD use `IDENTITY` generation unless an alternative generation strategy is justified.
6. Numeric primary keys MUST be immutable.
7. Numeric primary keys MUST NOT be reused after deletion.
8. Numeric primary keys MUST NOT be exposed as externally meaningful identifiers.

Example:

```sql
-- Customer/Tables/Customer.sql
CREATE TABLE Customer.Customer
(
    Id BIGINT IDENTITY(1, 1) NOT NULL
);
```

```sql
-- Customer/Keys/PK_Customer.sql
ALTER TABLE Customer.Customer
    ADD CONSTRAINT PK_Customer
        PRIMARY KEY CLUSTERED (Id);
```

### 5.2 Unique external identifiers

1. Every application table MUST have a separate unique identifier column in addition to its numeric primary key.
2. The unique identifier MUST be of type `UNIQUEIDENTIFIER`.
3. The unique identifier MUST be `NOT NULL`.
4. The unique identifier MUST have a unique constraint or unique index.
5. The unique identifier MUST be immutable.
6. The unique identifier MUST be used when exposing a record identifier outside the database boundary.
7. Application integrations and external API contracts MUST NOT rely on numeric primary keys as public identifiers.
8. Foreign key relationships within the database SHOULD use numeric primary keys rather than unique identifiers.
9. Unique identifiers MUST NOT be used as a replacement for authorisation checks.
10. Unique identifiers MUST NOT be treated as secrets or access tokens.

Example:

```sql
-- Customer/Tables/Customer.sql
CREATE TABLE Customer.Customer
(
    Id BIGINT IDENTITY(1, 1) NOT NULL
    , ExternalId UNIQUEIDENTIFIER NOT NULL
    , Name NVARCHAR(200) NOT NULL
    , CreatedUtc DATETIME2(3) NOT NULL
);
```

```sql
-- Customer/Constraints/UQ_Customer_ExternalId.sql
ALTER TABLE Customer.Customer
    ADD CONSTRAINT UQ_Customer_ExternalId
        UNIQUE (ExternalId);
```

```sql
-- Customer/Constraints/DF_Customer_ExternalId.sql
ALTER TABLE Customer.Customer
    ADD CONSTRAINT DF_Customer_ExternalId
        DEFAULT NEWSEQUENTIALID() FOR ExternalId;
```

The primary key and the `DF_Customer_CreatedUtc` default are defined in their own files in the same way (section 4.4).

`NEWSEQUENTIALID()` SHOULD be considered when generating identifiers within SQL Server, particularly where the unique identifier is indexed. Application-generated identifiers MAY be used where required by integration or distributed creation scenarios.

### 5.3 Relationships

1. Foreign keys MUST reference the numeric primary key of the related table.
2. Foreign key constraints MUST be created to enforce referential integrity.
3. Cascading deletes MUST NOT be enabled without an explicit design justification.
4. Foreign key columns SHOULD have supporting indexes where query patterns or relationship operations warrant them.
5. Cross-database relationships MUST be handled explicitly rather than relying on unsupported assumptions about referential integrity.

## 6. SQL formatting and readability

### 6.1 General formatting

1. SQL MUST be formatted for human readability.
2. SQL MUST use consistent indentation and line spacing.
3. SQL keywords MUST be written in uppercase.
4. Database object and column names MUST use consistent casing.
5. Statements MUST be separated clearly.
6. Complex queries MUST be structured into logical sections.
7. Aliases MUST be meaningful and descriptive.
8. Unnecessary nesting and excessively compressed statements MUST be avoided.
9. SQL MUST NOT be written as a single compressed line.
10. Formatting MUST make joins, filters, projections and ordering easy to identify.

### 6.2 Leading commas

1. Commas MUST be placed at the beginning of a new line rather than at the end of the preceding line.
2. This convention MUST apply consistently to column lists, SELECT projections, INSERT column lists, function arguments where multiline, and other comma-separated SQL expressions.
3. SQL formatting MUST NOT mix leading-comma and trailing-comma conventions.

Preferred:

```sql
SELECT
    Customer.Id
    , Customer.ExternalId
    , Customer.Name
    , Customer.CreatedUtc
FROM Customer.Customer AS Customer
WHERE Customer.IsActive = 1
ORDER BY
    Customer.Name;
```

Not permitted:

```sql
SELECT Customer.Id,
       Customer.ExternalId,
       Customer.Name,
       Customer.CreatedUtc
FROM Customer.Customer AS Customer;
```

### 6.3 Aliases and query structure

1. Table aliases MUST be meaningful.
2. Single-character aliases MUST NOT be used.
3. Aliases SHOULD communicate the role of the table in the query.
4. `SELECT *` MUST NOT be used in application queries or stored procedures.
5. Selected columns MUST be explicit.
6. Joins MUST be expressed explicitly.
7. Implicit joins MUST NOT be used.
8. Query logic SHOULD be separated into readable sections.
9. Common table expressions MAY be used where they improve readability or structure.
10. Temporary tables MAY be used where they provide a clear performance or maintainability benefit.

Example:

```sql
SELECT
    Customer.Id
    , Customer.ExternalId
    , Customer.Name
FROM Customer.Customer AS Customer
INNER JOIN Sales.[Order] AS [Order]
    ON [Order].CustomerId = Customer.Id
WHERE Customer.IsActive = 1;
```

## 7. Data types and columns

### 7.1 General data types

1. Columns MUST use the narrowest appropriate data type that safely represents the required values.
2. `NVARCHAR` SHOULD be used for Unicode text.
3. Variable-length text SHOULD use `VARCHAR` or `NVARCHAR` rather than fixed-length types unless fixed length is meaningful.
4. `DATETIME2` MUST be preferred over `DATETIME`.
5. `DECIMAL` or `NUMERIC` MUST be used for precise financial and business calculations.
6. `FLOAT` and `REAL` MUST NOT be used for monetary values or calculations requiring exact decimal precision.
7. `BIT` SHOULD be used for Boolean values.
8. `UNIQUEIDENTIFIER` MUST be used for the external unique identifier described in section 5.
9. `MAX` data types MUST only be used where the expected data size justifies them.
10. Data types MUST be consistent across related columns and foreign key relationships.

### 7.2 Date and time

1. Dates and times MUST be stored in a clearly defined and consistent representation.
2. UTC MUST be used for stored timestamps representing absolute points in time.
3. Columns storing UTC timestamps SHOULD use a `Utc` suffix.
4. `DATETIME2` SHOULD be used for UTC timestamps.
5. `SYSUTCDATETIME()` SHOULD be used for database-generated UTC timestamps.
6. Local time MUST NOT be stored as though it were UTC.
7. Time-zone information MUST be retained separately where the original time zone is meaningful to the business process.

### 7.3 Nullability

1. Columns MUST be `NOT NULL` unless null has a defined business meaning.
2. Null MUST NOT be used as a substitute for an arbitrary default.
3. Default values MUST reflect a meaningful business or technical requirement.
4. Queries MUST handle nullable values intentionally.
5. `IS NULL` and `IS NOT NULL` MUST be used for null comparisons.

## 8. Constraints and data integrity

1. Primary key constraints MUST be defined explicitly.
2. Foreign key constraints MUST be defined explicitly.
3. Unique constraints MUST be used to enforce uniqueness.
4. Check constraints SHOULD be used for data rules that can be enforced reliably within the database.
5. Default constraints MUST be named explicitly.
6. Constraint names MUST follow the database naming conventions.
7. Data integrity MUST NOT depend solely on application-level validation.
8. Constraints MUST NOT be disabled or bypassed during normal application operation.
9. Referential integrity MUST be preserved during data imports and migrations.
10. Unique business values MUST be protected by database constraints where required.

## 9. Indexing and query performance

### 9.1 Index design

1. Indexes MUST be designed around actual query and write patterns.
2. Primary keys MUST have an appropriate supporting index.
3. Unique external identifiers MUST have a unique supporting index or constraint.
4. Foreign key columns SHOULD be indexed where appropriate.
5. Indexes MUST NOT be added indiscriminately.
6. Indexes MUST be reviewed for their impact on write performance and storage.
7. Included columns SHOULD be used where they provide a meaningful covering-index benefit.
8. Filtered indexes MAY be used where they suit the data distribution and query patterns.
9. Index definitions MUST be documented or otherwise understandable from their names and purpose.

### 9.2 Query performance

1. Queries MUST retrieve only the data required.
2. Filters SHOULD be applied as early as practical.
3. Functions MUST NOT be applied to indexed columns in predicates where doing so prevents efficient index use, unless justified.
4. Non-SARGable predicates SHOULD be avoided.
5. Unnecessary sorting MUST be avoided.
6. Query plans SHOULD be examined for complex or performance-sensitive queries.
7. Performance MUST be assessed using representative data volumes and distributions.
8. Query performance MUST NOT be optimised based solely on small development datasets.

### 9.3 Transactions

1. Related data modifications MUST be performed within an appropriate transaction.
2. Transactions MUST be kept as short as practical.
3. Transactions MUST NOT remain open while waiting for external services or user interaction.
4. Isolation levels MUST be chosen according to consistency requirements.
5. Deadlocks MUST be considered when designing concurrent operations.
6. Retry handling MUST only be implemented where the operation is safe to retry.

## 10. Stored procedures

### 10.1 General requirements

1. Stored procedures MAY be used where they provide a suitable data-access or performance approach.
2. Stored procedures MUST be organised into appropriate database schemas.
3. Stored procedure names MUST be descriptive and consistent.
4. Stored procedures MUST use explicitly declared parameters.
5. Parameters MUST use appropriate data types and lengths.
6. Parameters MUST NOT use unnecessarily broad data types.
7. Stored procedures MUST return predictable result sets.
8. Result column names and data types MUST be stable and intentional.
9. Stored procedures MUST NOT return implementation-specific metadata unnecessarily.
10. Stored procedures MUST be readable and formatted according to section 6.

### 10.2 Parameter sniffing

1. Every stored procedure MUST be assessed for parameter sensitivity and potential parameter sniffing issues.
2. Stored procedures MUST be designed to avoid significant performance degradation caused by unsuitable cached execution plans.
3. Parameter sniffing MUST be addressed using a mitigation appropriate to the procedure's query patterns and data distribution.
4. A mitigation MUST NOT be applied indiscriminately without considering its performance consequences.
5. The chosen approach SHOULD be documented for procedures with material parameter sensitivity.

Potential approaches include:

- Query-level `OPTION (RECOMPILE)` where compilation cost is justified.
- `OPTIMIZE FOR UNKNOWN` where an average or density-based plan is appropriate.
- `OPTIMIZE FOR` a representative value where the workload is sufficiently predictable.
- Separate query branches for materially different parameter scenarios.
- Temporary tables to improve cardinality estimation for complex intermediate results.
- Parameter Sensitive Plan optimisation where supported and appropriate.
- Dynamic SQL with parameterisation where it provides a justified plan-selection benefit.

The following MUST be considered:

- Data distribution and skew.
- Frequency of execution.
- Compilation cost.
- Plan-cache behaviour.
- SQL Server version and compatibility level.
- Whether different parameter values require materially different execution plans.

`WITH RECOMPILE` MUST NOT be used as a blanket default for all stored procedures.

### 10.3 Procedure implementation

1. `SET NOCOUNT ON` MUST be used in stored procedures unless there is a specific reason not to.
2. Error handling MUST be implemented appropriately.
3. `SET XACT_ABORT ON` SHOULD be used for transactional procedures unless the procedure requires different behaviour.
4. Transactions MUST be explicitly managed.
5. `TRY...CATCH` SHOULD be used where procedural error handling or transaction management is required.
6. Errors MUST NOT be silently swallowed.
7. Stored procedures MUST NOT return arbitrary success values when an operation has failed.
8. `SCOPE_IDENTITY()` or an appropriate `OUTPUT` clause SHOULD be used when obtaining newly generated numeric identities.
9. Dynamic SQL MUST use parameterisation.
10. Dynamic SQL MUST NOT be constructed by concatenating untrusted input.

Example:

```sql
CREATE OR ALTER PROCEDURE Customer.GetCustomerByExternalId
    @ExternalId UNIQUEIDENTIFIER
AS
BEGIN
    SET NOCOUNT ON;

    SELECT
        Customer.Id
        , Customer.ExternalId
        , Customer.Name
    FROM Customer.Customer AS Customer
    WHERE Customer.ExternalId = @ExternalId;
END;
```

### 10.4 Stored procedure data access

1. Stored procedure access MUST remain associated with the relevant Product feature.
2. Generic repository abstractions MUST NOT be introduced solely to wrap stored procedures.
3. Feature-level extension blocks MUST be used for dependency composition in the Port, as defined by ARCH-001.
4. Stored procedure execution MUST use typed parameters and explicit result mappings.
5. Stored procedure contracts MUST be treated as part of the feature's data-access contract.
6. Changes to procedure parameters or result sets MUST be coordinated with their consumers.
7. Stored procedure execution MUST support cancellation where the chosen data-access technology allows it.

## 11. Data access from .NET

### 11.1 Entity Framework Core

1. Where Entity Framework Core is used, the `DbContext` MUST belong to the Product and MUST be used directly by Product feature services, or by Ports for operations without business rules (ARCH-001 section 5.4).
2. Repository patterns MUST NOT be introduced on top of Entity Framework Core.
3. EF Core queries SHOULD use projections to retrieve only required columns.
4. Tracking MUST be disabled for read-only queries where appropriate.
5. Transactions MUST be used where multiple operations require atomicity.
6. EF Core concurrency mechanisms MUST be used where appropriate.
7. Database-generated values MUST be handled explicitly.
8. Migrations and schema changes MUST be managed as part of the database deployment process.

### 11.2 Stored procedures and other data-access approaches

1. Where stored procedures are used, feature-level extension blocks MUST be used for Port-owned dependency composition.
2. Feature-specific data access MUST NOT be hidden behind generic repository abstractions.
3. Typed parameters and explicit result mappings MUST be used.
4. The selected data-access approach SHOULD remain consistent within a feature unless there is a justified reason to combine approaches.
5. Database access MUST remain within the Product feature's intended implementation boundary.

## 12. Concurrency and versioning

1. Mutable data MUST have an appropriate concurrency strategy.
2. Write operations MUST detect conflicting changes.
3. SQL Server `ROWVERSION` SHOULD be used as a concurrency token where appropriate.
4. A `ROWVERSION` column MUST NOT be treated as a date or time value.
5. Updates and deletes MUST verify the expected version.
6. A failed concurrency check MUST be reported to the calling application.
7. Stale writes MUST NOT silently overwrite newer data.
8. Concurrency checks and writes MUST be atomic.
9. Stored procedures MUST implement equivalent version checks when performing writes.
10. Application and API layers MUST translate concurrency conflicts into their appropriate externally observable behaviour.

Example:

```sql
-- Customer/Tables/Customer.sql
CREATE TABLE Customer.Customer
(
    Id BIGINT IDENTITY(1, 1) NOT NULL
    , ExternalId UNIQUEIDENTIFIER NOT NULL
    , Name NVARCHAR(200) NOT NULL
    , Version ROWVERSION NOT NULL
);
```

The table's keys and constraints are defined in their own files (section 4.4).

## 13. Security and permissions

1. Database access MUST use least-privilege permissions.
2. Application identities MUST NOT be granted unnecessary administrative permissions.
3. SQL authentication credentials MUST NOT be embedded in source code.
4. Managed identities SHOULD be used where supported and appropriate.
5. Dynamic SQL MUST be parameterised.
6. User input MUST NOT be concatenated directly into executable SQL.
7. Sensitive data MUST be protected according to its classification.
8. Database permissions SHOULD be granted at schema or object level where appropriate.
9. Direct application access to database objects SHOULD be restricted to the objects it requires.
10. Database audit and monitoring capabilities SHOULD be used where appropriate.

## 14. Deployment and schema changes

1. Database schema changes MUST be version controlled.
2. Database changes MUST be repeatable and deployable through an automated process.
3. Deployment scripts MUST be reviewed and tested.
4. Destructive schema changes MUST be explicitly identified.
5. Deployment MUST consider application compatibility during rollout.
6. Database changes SHOULD follow an expand-and-contract approach where application and database deployments cannot be atomic.
7. Data migrations MUST be designed to avoid unintended data loss.
8. Large data migrations SHOULD be performed in controlled batches where appropriate.
9. Database deployment MUST NOT rely on undocumented manual changes.
10. Deployment mechanisms MAY use DACPAC/SQL Database Projects or another justified database deployment approach.

## 15. Testing

1. Database schema changes MUST be tested before deployment.
2. Stored procedures MUST be tested against representative data.
3. Constraints and relationships MUST be tested.
4. Concurrency behaviour MUST be tested.
5. Parameter-sensitive stored procedures MUST be tested with materially different parameter values and data distributions.
6. Performance-sensitive queries SHOULD be tested with representative data volumes.
7. Tests that exercise a real database MUST be acceptance tests, as defined in ARCH-001, and SHOULD use a SQL Server container provided by Testcontainers. Integration tests mock external dependencies, including the database.
8. Tests MUST verify actual database behaviour rather than relying exclusively on mocks.
9. Database tests MUST be repeatable and isolated.
10. Test data MUST not depend on execution order or pre-existing database state.

## 16. Prohibited practices

The following are not permitted:

- Using non-numeric primary keys for application tables.
- Omitting the separate unique identifier from application tables.
- Exposing numeric primary keys as externally meaningful identifiers.
- Using arbitrary or meaningless database object names.
- Using `SELECT *` in application queries or stored procedures.
- Using trailing-comma formatting instead of the required leading-comma convention.
- Scattering unparameterised dynamic SQL throughout the database.
- Ignoring parameter sniffing in stored procedures.
- Applying `OPTION (RECOMPILE)` indiscriminately.
- Introducing repository patterns over EF Core.
- Silently overwriting data during concurrency conflicts.
- Disabling database constraints as a normal application practice.
- Relying exclusively on application code for data integrity.
- Making undocumented manual production schema changes.
- Declaring keys, constraints or indexes inside `CREATE TABLE`, or defining more than one database object in a file.

## 17. Exceptions

Exceptions to this standard MUST be justified by a technical requirement.

Exceptions SHOULD be documented alongside the relevant implementation or in an appropriate ADR where the decision has wider architectural implications.

External integration requirements, legacy schemas and platform constraints MAY require alternative approaches where they cannot reasonably be avoided.

## 18. Compliance

All new SQL Server database implementations MUST comply with this standard.

Code reviews SHOULD check compliance, particularly around primary keys, external identifiers, SQL readability, data integrity, indexing, stored procedures, parameter sniffing and concurrency.

Automated SQL formatting, static analysis and database acceptance tests SHOULD enforce requirements where practical.

## 19. Related documents

- ARCH-001 — .NET Product Architecture Standard
- CODE-001 — .NET Coding Standards
- API-001 — .NET API Coding Standard

## 20. Change history

| Version | Change |
|---|---|
| 1.0 | Initial SQL Server database standard covering schema design, numeric primary keys, unique external identifiers, SQL formatting, stored procedures, parameter sniffing, indexing, concurrency, security and deployment |
| 1.1 | Aligned database testing with ARCH-001 test categories: real-database tests are acceptance tests using Testcontainers; integration tests mock the database |
| 1.2 | Added section 4.4: one object per file, in a folder per schema and object kind; keys, constraints and indexes are defined in their own files, not inside `CREATE TABLE`; updated the examples |
| 1.3 | Aligned EF Core data access with ARCH-001 feature services |

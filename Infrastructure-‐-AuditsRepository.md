# Overview

The `AuditsRepository` class, located in the `ModularNet.Infrastructure.Implementations` namespace, is responsible for the data persistence logic related to audit trail records. It implements the `IAuditsRepository` interface defined in the Infrastructure layer contracts. Its primary function is to write `ModularNetAudit` entities to the underlying database.

# Dependencies

This repository relies on the following injected services:

* `IDbConnectionFactory`: A factory service used to obtain database connections and connection strings, abstracting the specific connection details.
* `ILogger<LogsRepository>`: Used for logging within the repository. *(Note: The generic type parameter `LogsRepository` seems incorrect based on the class name; it should likely be `ILogger<AuditsRepository>`)*.

# Core Logic & Methods

### `async Task WriteAuditToDb(ModularNetAudit modularNetAudit)`

* **Purpose:** Inserts a new audit log record into the database.
* **Mechanism:**
    1. Retrieves the appropriate database connection string via `_dbConnectionFactory.GetDbConnectionString()`.
    2. Defines a raw SQL `INSERT` statement specifically targeting the `modularNet_audits` table. The SQL includes placeholders (`@audit_timestamp`, `@user_id`, etc.) for parameters.
    3. Obtains an active database connection using `_dbConnectionFactory.GetDbConnection()`. The `await using` statement ensures the connection is properly disposed of after use.
    4. Executes the SQL command asynchronously using the **Dapper** micro-ORM's `ExecuteAsync` extension method.
    5. Passes an anonymous object containing the values for the SQL parameters, mapping data from the input `modularNetAudit` object (`UserId`, `AuditType`, `Meta`) and using `DateTime.UtcNow` for the `audit_timestamp`.

# Role in ModularNet Architecture

As part of the **Infrastructure layer**, the `AuditsRepository`:

* Implements the low-level data access logic for persisting audit records, fulfilling the contract defined by `IAuditsRepository`.
* Encapsulates the specific SQL commands and database interaction details, hiding them from the Business Logic layer (`AuditsManager`).
* Relies on `IDbConnectionFactory` for managing database connections, promoting consistency across repositories.
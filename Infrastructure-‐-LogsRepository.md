# Overview

The `LogsRepository` class, part of the `ModularNet.Infrastructure.Implementations` namespace, is responsible for the data persistence logic for application log entries. It implements the `ILogsRepository` interface defined in the Infrastructure layer. Its primary function is to write structured log data (`ModularNetLog` entities) to the application's database.

This repository is typically used by the `LogsManager` in the Business Logic layer, especially when the manager decides (based on its de-duplication logic) that a log entry needs to be persisted.

# Dependencies

This repository relies on the following injected services:

* `IDbConnectionFactory`: Provides database connections and connection strings.
* `ILogger<LogsRepository>`: Used for logging within the repository itself.

# Responsibilities & Methods

### `async Task WriteLogToDb(ModularNetLog modularNetLog)`

* **Purpose:** Inserts a single log entry record into the `modularNet_logs` database table.
* **Mechanism:**
    1. Retrieves the database connection string using `_dbConnectionFactory.GetDbConnectionString()`.
    2. Defines a raw SQL `INSERT` statement targeting the `modularNet_logs` table. The statement includes columns like `id`, `log_timestamp`, `log_level`, `log_message`, `log_exception`, and `log_properties`, with corresponding parameter placeholders (e.g., `@id`, `@log_timestamp`).
    3. Obtains a database connection via `_dbConnectionFactory.GetDbConnection()`. The `await using` statement ensures proper disposal.
    4. Executes the `INSERT` command asynchronously using the **Dapper** micro-ORM's `ExecuteAsync` extension method.
    5. Passes an anonymous object to Dapper containing the values for the SQL parameters, mapping directly from the properties of the input `modularNetLog` object (`Id`, `LogTimeStamp`, `LogLevel`, `LogMessage`, `LogException`, `LogProperties`).

# Role in ModularNet Architecture

As a component of the **Infrastructure layer**, the `LogsRepository`:

* Implements the `ILogsRepository` contract, handling the specific database operations for persisting log entries.
* Encapsulates the SQL commands and database interaction details required for log storage, abstracting these away from the Business Logic layer (`LogsManager`).
* Relies on `IDbConnectionFactory` for consistent database connection management.
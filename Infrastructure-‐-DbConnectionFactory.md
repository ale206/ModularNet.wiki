# Overview

The `DbConnectionFactory`, located in the `ModularNet.Infrastructure.Implementations` namespace, serves as a factory class responsible for creating database connections and retrieving the appropriate database connection string for the application. It implements the `IDbConnectionFactory` interface.

Its key role is to centralize the logic for obtaining connection strings based on the current hosting environment (Development vs. non-Development) and to provide configured database connection objects (`DbConnection`) to repositories.

# Dependencies

This factory relies on several injected services:

* `IConfiguration`: Used to access configuration values, specifically the connection string during development.
* `IHostingEnvironment` (or `IWebHostEnvironment`): Used to determine the current runtime environment.
* `ISecretsRepository`: An interface used to retrieve secrets (like the production connection string) securely from a configured store (e.g., Azure Key Vault).
* `ILogger<DbConnectionFactory>`: For logging factory operations.

# Responsibilities & Methods

### `async Task<string> GetDbConnectionString()`

* **Purpose:** Determines and returns the correct database connection string based on the current environment.
* **Mechanism:**
    1. Checks if the application is running in the `Development` environment using `_hostingEnvironment.IsDevelopment()`.
    2. **If Development:** Retrieves the connection string named `"ModularNetConnectionString"` directly from the standard `IConfiguration` sources (e.g., `appsettings.Development.json`, User Secrets). Throws an exception if this connection string is not found.
    3. **If Not Development (Staging, Production, etc.):**
        * Calls `_secretsRepository.GetSecret("connection-string")` to fetch the connection string from the secure secret store, using the secret name `"connection-string"`.
        * Throws an exception if the secret cannot be retrieved.
    4. *(Note: A `//TODO` comment suggests future logic might be added to handle different non-development environments like "STG" specifically, but currently, all non-development environments use the same secret retrieval logic).*

### `DbConnection GetDbConnection(string connectionString)`

* **Purpose:** Creates and returns a new, ready-to-use database connection object based on a provided connection string.
* **Mechanism:**
    1. **Dapper Configuration:** Sets `Dapper.DefaultTypeMap.MatchNamesWithUnderscores = true`. This global Dapper setting helps automatically map database column names containing underscores (e.g., `user_id`) to PascalCase C# property names (e.g., `UserId`) and assists with correct `DateTime` handling from MySQL/MariaDB.
    2. **Connection Instantiation:** Creates and returns a new instance of `MySqlConnector.MySqlConnection`, passing the `connectionString`. This explicitly indicates the application is configured to connect to a **MySQL** or **MariaDB** database.

## Technology

* **Database Connector:** Uses `MySqlConnector` library for connecting to MySQL/MariaDB databases.
* **Micro-ORM:** Configures Dapper mapping conventions (`DefaultTypeMap`). Repositories using this factory likely use Dapper for data access.

# Role in ModularNet Architecture

As part of the **Infrastructure layer**, the `DbConnectionFactory`:

* **Centralizes Connection Management:** Provides a single point for creating database connections and managing connection strings.
* **Environment-Aware Configuration:** Encapsulates the logic for retrieving connection strings securely based on the environment (configuration/User Secrets for Dev, Key Vault for Prod/Staging).
* **Abstraction:** Provides the `IDbConnectionFactory` interface, allowing repositories to depend on the factory abstraction rather than directly on `IConfiguration`, `IHostingEnvironment`, or `ISecretsRepository`. This simplifies repository implementations.
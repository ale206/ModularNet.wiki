# Overview

The `UsersSettingsRepository`, residing in the `ModularNet.Infrastructure.Implementations` namespace, is the data access component responsible for managing user-specific settings stored in the database. It implements the `IUsersSettingsRepository` interface and handles fetching, creating, and updating records in the `user_setting` table.

# Dependencies

This repository depends on the following injected services:

* `IDbConnectionFactory`: Used to obtain database connections and connection strings.
* `ILogger<UsersSettingsRepository>`: For logging repository operations.

# Responsibilities & Methods

### `async Task<IEnumerable<UserSettingDto>> GetUserSettings(Guid userId)`

* **Purpose:** Retrieves all active (`is_enabled = 1`, `deleted_on IS NULL`) settings associated with a specific `userId`.
* **Mechanism:**
    1. Retrieves the database connection string.
    2. Defines a SQL `SELECT` query targeting the `user_setting` table, filtering by `user_id` and ensuring the record is active.
    3. Obtains a database connection.
    4. Executes the query using **Dapper**'s `QueryAsync<UserSettingDto>` method, mapping the results to `UserSettingDto` objects.
    5. Returns the collection of retrieved `UserSettingDto` objects. *(Note: This method returns DTOs, while other methods operate on the `UserSetting` domain entity).*

### `async Task CreateUserSetting(UserSetting userSetting)`

* **Purpose:** Inserts a new record into the `user_setting` table.
* **Mechanism:**
    1. Retrieves the connection string.
    2. Defines a SQL `INSERT` statement for the `user_setting` table.
    3. Obtains a database connection.
    4. Executes the `INSERT` command using Dapper's `ExecuteAsync`.
    5. Maps data from the input `UserSetting` domain entity to the SQL parameters (`id`, `user_id`, `setting_name`, `setting_value`, `meta`).
    6. Sets `is_enabled` to `true` and `created_on` to the current UTC time during insertion.

### `async Task UpdateUserSetting(UserSetting userSetting)`

* **Purpose:** Updates an existing user setting record in the database.
* **Mechanism:**
    1. Retrieves the connection string.
    2. Defines a SQL `UPDATE` statement for the `user_setting` table. It updates `setting_name`, `setting_value`, `is_enabled`, `meta`, and `modified_on`.
    3. **Important:** The `WHERE` clause in this update statement filters **only by `setting_name` (`WHERE setting_name = @setting_name`)**. This implies that `setting_name` must uniquely identify the record to be updated within the context this method is called (likely intended to be unique per user, enforced by the calling `UsersSettingsManager` logic). Using `Id` or a combination of `UserId` and `SettingName` in the `WHERE` clause would typically be safer.
    4. Obtains a database connection.
    5. Executes the `UPDATE` command using Dapper's `ExecuteAsync`, mapping values from the input `userSetting` object.

# Role in ModularNet Architecture

As part of the **Infrastructure layer**, the `UsersSettingsRepository`:

* Implements the `IUsersSettingsRepository` contract, handling database operations for user settings.
* Encapsulates the specific SQL queries required for CRUD operations on the `user_setting` table.
* Abstracts the database persistence details from the Business Logic layer (`UsersSettingsManager`).
* Relies on `IDbConnectionFactory` for database connections.
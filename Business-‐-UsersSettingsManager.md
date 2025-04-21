# Overview

The `UsersSettingsManager`, found within the `ModularNet.Business.Implementations` namespace, is responsible for managing user-specific settings and preferences within the application. It implements the `IUsersSettingsManager` interface and handles the retrieval, creation, and updating of these settings, incorporating an In-Memory caching strategy to optimise performance.

# Dependencies

This manager collaborates with the following injected services:

* `IUsersSettingsRepository`: An interface (implemented in Infrastructure) that provides the data access methods for reading and writing `UserSetting` data to the persistent store (database).
* `ICacheManager`: Used to interact with the caching system (specifically In-Memory cache here) for storing and invalidating user settings data.

# Core Logic & Methods

### `async Task<List<UserSetting>> GetUserSettingsByUserId(Guid userId)`

* **Purpose:** Retrieves a list of all settings associated with the specified `userId`.
* **Caching Mechanism:** Implements a cache-aside pattern:
    1.  **Construct Cache Key:** Creates a unique cache key for the user's settings (e.g., `"{userId}-settings"`). *(Note: A `//TODO` in the code indicates this key format is replicated and could potentially be centralized).*
    2.  **Check Cache:** Attempts to fetch the settings list from the In-Memory cache using `_cacheManager.GetFromCache`.
    3.  **Cache Hit:** If the settings list is found in the cache, it's returned directly.
    4.  **Cache Miss:** If the settings are not in the cache:
        * It calls `_usersSettingsRepository.GetUserSettings(userId)` to retrieve the settings DTOs from the database.
        * It maps these DTOs to a `List<UserSetting>` domain entities.
        * It saves this list into the In-Memory cache using `_cacheManager.SaveInCache`, applying a cache duration of one month (2,592,000 seconds). *(Note: A `//TODO` in the code indicates this duration is replicated in the update method).*
        * The list fetched from the repository is then returned.

### `async Task<List<UserSetting>> CreateOrUpdateUserSettings(CreateOrUpdateUserSettingsRequest createOrUpdateUserSettingsRequest)`

* **Purpose:** Creates new settings or updates existing settings for a user based on a collection of settings provided in the request. This method handles batch updates efficiently.
* **Mechanism:**
    1.  **Validation:** Checks if the input `UserSettings` list in the request is empty; throws an exception if it is.
    2.  **Identify User & Cache Key:** Determines the target `userId` from the first setting in the request and constructs the same cache key as the get method (`"{userId}-settings"`). *(Note: `//TODO` regarding key replication applies here too).*
    3.  **Invalidate Cache:** Removes the existing cached entry for this user's settings using `_cacheManager.RemoveFromCache` to ensure data consistency.
    4.  **Fetch Current Settings:** Retrieves the user's current settings from the database via `_usersSettingsRepository.GetUserSettings(userId)`.
    5.  **Differentiate Create vs. Update:** Iterates through the settings provided in the **request**:
        * Compares each requested setting's `SettingName` against the `currentUserSettings` fetched from the database.
        * If a setting with the same name exists, it's marked for **update** (preserving its existing `Id`).
        * If it doesn't exist, it's marked for **creation** (a new `Guid` is assigned, `IsEnabled` is set to `true`).
    6.  **Persist Changes:**
        * Iterates through the list of settings marked for update and calls `_usersSettingsRepository.UpdateUserSetting` for each.
        * Iterates through the list of settings marked for creation and calls `_usersSettingsRepository.CreateUserSetting` for each.
    7.  **Combine Results:** Creates a combined list containing both the updated and newly created settings.
    8.  **Update Cache:** Saves the final combined list (`allSettings`) back into the In-Memory cache with the one-month expiration. *(Note: `//TODO` regarding expiration replication).*
    9.  **Return Result:** Returns the combined list of settings reflecting the state after the create/update operations.

# Role in ModularNet Architecture

As a component of the **Business Logic layer**, the `UsersSettingsManager`:

* Encapsulates the workflow for managing user settings data.
* Implements caching logic (cache-aside reads, cache invalidation on writes) to optimize performance.
* Coordinates interactions between the application's need for user settings (e.g., from `UsersSettingsController`) and the underlying data storage (`IUsersSettingsRepository`) and caching (`ICacheManager`) mechanisms.

## TODO Notes

The implementation contains comments (`//TODO`) indicating areas for potential improvement:

* The format for generating cache keys (`$"{userId}-settings"`) is duplicated in both methods.
* The cache expiration duration (one month) is duplicated in both methods.
    These could potentially be centralised in configuration or constants for better maintainability.
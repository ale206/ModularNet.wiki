# Overview

The `UsersSettingsController` is dedicated to managing user-specific settings or preferences within the ModularNet application. It provides endpoints for retrieving and modifying settings linked to a user's account.

Like other sensitive controllers in this API, access is restricted:

* **Authentication:** Requires a valid authentication token (`[Authorize]`).
* **Specific Scope:** The token must include the `ModularNet.Api.Access` scope (`[RequiredScope("ModularNet.Api.Access")]`).

It depends on the following injected services:

* `ILogger<UsersSettingsController>`: For logging controller operations.
* `IUsersSettingsManager`: Provides the business logic interface for fetching, creating, and updating user settings data.

## Endpoints

### 1. Get User Settings for Current User

* **Route:** `POST /userssettings/get-by-user`
* **Attribute Note:** This endpoint uses `[HttpPost]` which is slightly unconventional for a 'get' operation. This might be due to implementation details related to retrieving the user ID from the request context rather than URL parameters.
* **Authorization:** Requires authentication and `ModularNet.Api.Access` scope.
* **Purpose:** Retrieves all settings associated with the currently authenticated user.
* **Logic:**
    1.  Retrieves the internal User ID of the currently authenticated user from `HttpContext.Items["UserId"]` (populated by `UserIdExtractionMiddleware`). Throws an exception if the User ID is not found.
    2.  Parses the retrieved ID into a `Guid`.
    3.  Calls `_usersSettingsManager.GetUserSettingsByUserId` with the User ID to fetch the list of settings.
    4.  **If settings are found:** Returns `200 OK` with the `IEnumerable<UserSetting>` collection in the response body.
    5.  **If no settings are found:** Returns `204 No Content`.
    6.  Catches exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200 (with `IEnumerable<UserSetting>` body), 204, 401, 403, 500.

### 2. Create or Update User Settings

* **Route:** `POST /userssettings/create-or-update`
* **Authorization:** Requires authentication and `ModularNet.Api.Access` scope.
* **Purpose:** Creates new user settings or updates existing ones based on the data provided in the request. This likely handles multiple settings at once.
* **Request Body:** Expects a `CreateOrUpdateUserSettingsRequest` object, which presumably contains a collection of `UserSetting` data to be saved.
* **Logic:**
    1.  Receives the `CreateOrUpdateUserSettingsRequest` data from the request body.
    2.  Performs a basic validation check to ensure the request actually contains settings to process; returns `400 Bad Request` if the settings collection is empty.
    3.  Calls `_usersSettingsManager.CreateOrUpdateUserSettings`, passing the request object. The manager handles the logic for determining whether to insert new settings or update existing ones based on the provided data (likely matching on User ID and setting keys).
    4.  The manager returns the final state of the user's settings after the operation.
    5.  The controller returns `200 OK` with the resulting `IEnumerable<UserSetting>` collection in the response body.
    6.  Catches exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200 (with `IEnumerable<UserSetting>` body), 400, 401, 403, 500.
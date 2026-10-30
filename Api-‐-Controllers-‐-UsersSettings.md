# `UsersSettingsController` (`ModularNet.Api.Controllers`)

Manages user-specific settings. All endpoints require `[Authorize]` and `[RequiredScope("ModularNet.Api.Access")]`.

**Dependencies:** `ILogger<UsersSettingsController>`, `IUsersSettingsManager`

## Endpoints

| Method & Route | Description |
|---|---|
| `POST /userssettings/get-by-user` | Retrieves settings for the current user (`HttpContext.Items["UserId"]`) via `_usersSettingsManager.GetUserSettingsByUserId`. |
| `POST /userssettings/create-or-update` | Batch creates or updates settings from `CreateOrUpdateUserSettingsRequest` via `_usersSettingsManager.CreateOrUpdateUserSettings`. |

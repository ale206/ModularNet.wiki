# `UsersSettingsManager` (`ModularNet.Business.Implementations`)

Implements `IUsersSettingsManager` to read, create, and update user settings with in-memory caching. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `IUsersSettingsRepository`, `ICacheManager`, `IUnitOfWork`

## Methods

- **`Task<List<UserSetting>> GetUserSettingsByUserId(Guid userId)`**: Returns settings from `CacheType.InMemory` (`{userId}-settings`) if cached; otherwise queries `_usersSettingsRepository.GetUserSettings(userId)`, maps to `List<UserSetting>`, caches for 30 days, and returns the list.
- **`Task<List<UserSetting>> CreateOrUpdateUserSettings(CreateOrUpdateUserSettingsRequest createOrUpdateUserSettingsRequest)`**: Invalidates the user's settings cache, compares requested settings with existing database records by `SettingName`, atomically executes batch updates (`UpdateUserSetting`) and inserts (`CreateUserSetting`) within an `_unitOfWork` transaction, caches the combined result, and returns it.

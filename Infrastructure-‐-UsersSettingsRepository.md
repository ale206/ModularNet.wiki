# `UsersSettingsRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `IUsersSettingsRepository` for MySQL CRUD operations on the `user_setting` table using Dapper. Registered in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IDbConnectionFactory`, `ILogger<UsersSettingsRepository>`

## Methods

- **`Task<IEnumerable<UserSettingDto>> GetUserSettings(Guid userId)`**: Queries active (`is_enabled = 1 AND deleted_on IS NULL`) settings for `userId`.
- **`Task CreateUserSetting(UserSetting userSetting)`**: Inserts a new record into `user_setting`.
- **`Task UpdateUserSetting(UserSetting userSetting)`**: Updates `setting_value`, `is_enabled`, `meta`, and `modified_on` for the matching `setting_name`.

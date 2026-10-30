# `AppSettingsRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `IAppSettingsRepository` to bind and return the `AppSettings` section from `IConfiguration`. Registered as a Singleton in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IConfiguration`, `ILogger<AppSettingsRepository>`

## Methods

- **`AppSettings GetAppSettings()`**: Reads `_configuration.GetSection("AppSettings").Get<AppSettings>()` and returns the bound `AppSettings` object (or a new `AppSettings` instance if null).

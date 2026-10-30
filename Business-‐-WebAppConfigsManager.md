# `WebAppConfigsManager` (`ModularNet.Business.Implementations`)

Implements `IWebAppConfigsManager` to expose frontend web application configuration. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `ILogger<WebAppConfigsManager>`, `IAppSettingsManager`

## Methods

- **`Task<WebAppConfigs> GetWebAppConfigs()`**: Retrieves `AppSettings` via `_appSettingsManager.GetAppSettings()` and returns the `WebAppConfigs` section.

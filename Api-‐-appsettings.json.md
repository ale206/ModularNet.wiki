# Overview

The `appsettings.json` file serves as the **base configuration file** for the ModularNet ASP.NET Core application. It uses a JSON format to define the structure and default values for application settings, logging, connection strings, and third-party service configurations.

## Configuration Loading & Overrides

While ASP.NET Core typically loads configuration from multiple sources in a specific order (e.g., `appsettings.json`, `appsettings.{Environment}.json`, Environment Variables, Command-line args), this project employs a **custom consolidation strategy** using the `AppSettingsManager` service, particularly for the `AppSettings` section.

Here's how it works:

1.  **Base & Environment Loading:** ASP.NET Core initially loads configuration from `appsettings.json` and potentially `appsettings.{Environment}.json`, environment variables, etc., into the `IConfiguration` service. Standard overrides apply at this stage for many settings.
2.  **`AppSettingsManager` Intervention:** When the application needs the `AppSettings` object, it requests it via `IAppSettingsManager`.
3.  **Development Environment:** If the application is running in the `Development` environment, `AppSettingsManager` returns the `AppSettings` section as loaded directly from `IConfiguration`. Secrets for development should be managed using **.NET User Secrets**.
4.  **Non-Development Environments (Staging, Production, etc.):**
    * `AppSettingsManager` first loads the `AppSettings` section from `IConfiguration`.
    * It then **explicitly overrides specific sensitive fields** within the loaded `AppSettings` object by fetching their values directly from **Azure Key Vault** using the `ISecretsManager`.
    * This means that for fields like `EncryptionSalt`, `InitializationVector`, `AzureEmailService.ConnectionString`, and `AzureEmailService.SenderEmail`, the values defined in `appsettings.json` are **ignored** in favor of the value retrieved securely from Key Vault.

Therefore, values for secrets in `appsettings.json` should be treated purely as placeholders or defaults for structure, not as the actual production values.

## Configuration Sections

*(Descriptions for `Serilog`, `ApplicationInsights`, and `ConnectionStrings` remain largely the same, but keep the sensitivity warnings)*

### 1. `Serilog`

This section configures the Serilog logging library used throughout the application.

* **`Using`**: Specifies assemblies containing Serilog sinks or extensions to load (e.g., `Serilog.Sinks.Console`).
* **`MinimumLevel.Default`**: Sets the default minimum level for log events that will be processed (e.g., "Information"). Events below this level are ignored.
* **`WriteTo`**: Defines the output targets (sinks) for log events.
    * **`Name: "Console"`**: Configures logging to the standard console output.
    * **`Args.outputTemplate`**: Specifies a custom format for console log messages, including timestamp, source context, level, message, and exception details.
* **`Enrich`**: Specifies enrichers that add contextual information to log events (e.g., `FromLogContext`, `WithMachineName`, `WithThreadId`).
* **`Properties.Application`**: Adds a global property named "Application" with the value "ModularNet Api" to all log events generated.

### 2. `AppSettings`

A custom section grouping various application-specific settings. Values here are subject to the override logic described above via `AppSettingsManager`.

* **`KeyVault.VaultUri`**: The URL of the Azure Key Vault instance used for secrets management.
* **`AllowedHosts`**: Standard ASP.NET Core setting.
* **`AzureLogAnalyticsConfig.MinimumLevel`**: Defines a minimum logging level potentially used for filtering logs sent to Azure Log Analytics.
* **`ModularNetConfig`**: Core application behavior settings:
    * `FrontEndBaseUrl`: Base URL of the frontend application.
    * `IsEmailServiceEnabled`: Flag to enable/disable email sending.
    * `EncryptionSalt`, `InitializationVector`: (**Placeholder/Sensitive**) Values likely used by `IEncryptManager`. *(Note: In non-Development environments, these values are overridden by secrets fetched from Azure Key Vault via `AppSettingsManager`.)*
    * `MemoryCacheEnabled`, `RedisCacheEnabled`: Flags to control caching mechanisms.
* **`AzureEmailService`**: Configuration for sending emails via Azure Communication Services:
    * `ConnectionString`: (**Placeholder/Sensitive**) Connection string. *(Note: In non-Development environments, this value is overridden by a secret fetched from Azure Key Vault via `AppSettingsManager`.)*
    * `SenderEmail`: (**Placeholder/Sensitive**) The sender email address. *(Note: In non-Development environments, this value is overridden by a secret fetched from Azure Key Vault via `AppSettingsManager`.)*
* **`WebAppConfigs`**: Settings potentially intended for consumption by the frontend:
    * `IsComingSoonPageActive`: Flag for frontend feature.
    * `FirebaseApiKey`, `FirebaseAuthDomain`, etc.: Firebase project configuration details needed for the frontend Firebase SDK. *(Note: API keys can be sensitive; consider if these should also be managed via Key Vault/Secrets Manager if exposed directly.)*
* **`FirebaseConfig`**: Backend-specific Firebase configuration:
    * `TokenUri`: (**Potentially Sensitive**) Google Identity Toolkit URL including the Firebase Web API Key.
    * `Audience`, `ValidIssuer`: Parameters used by the API backend to validate incoming Firebase JWTs.

### 3. `ConnectionStrings`

Defines connection strings for external data sources.

* **`ModularNetConnectionString`**: (**Placeholder/Sensitive**) Connection string for the main application database. *(Note: Use User Secrets locally; production value should be fetched securely, potentially via Key Vault if added to `AppSettingsManager` or configured directly via secure environment variables.)*
* **`RedisConnectionString`**: (**Placeholder/Sensitive**) Connection string for Azure Cache for Redis. *(Note: Use User Secrets locally; production value should be fetched securely, potentially via Key Vault if added to `AppSettingsManager` or configured directly via secure environment variables.)*

## Security Considerations

This configuration file defines the application's configuration structure and non-sensitive defaults. The `AppSettingsManager` ensures that critical secrets (`EncryptionSalt`, `InitializationVector`, `AzureEmailService` connection details) are loaded securely from **Azure Key Vault** in non-Development environments, overriding any placeholder values in this file. This is a recommended security practice.

* Placeholder values in `appsettings.json` for sensitive keys should **not** contain real credentials or production secrets.
* You can use **.NET User Secrets** during local development for sensitive values like local database passwords or development API keys.
* Ensure the application's deployed identity (Managed Identity or Service Principal) has appropriate permissions (`Get Secret`) in the configured Azure Key Vault instance, or any Vault instance you decide to use.
* Consider extending the `AppSettingsManager` pattern to fetch other sensitive data like database connection strings or Application Insights keys from Key Vault for maximum security in production.
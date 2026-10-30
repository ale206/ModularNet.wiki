# `Program.cs` & Service Registration (`ModularNet.Api`)

`Program.cs` is the entry point for `ModularNet.Api`. It bootstraps logging, authentication, Dependency Injection, and the HTTP middleware pipeline.

## Key Responsibilities

- **Logging (`ConfigureLogging`):** Configures Serilog from `appsettings.json` and writes to the console sink.
- **Culture (`ConfigureAppSettings`):** Sets the default culture to `en-GB`.
- **Services (`ConfigureServices` & `RegisterDomainServices`):**
  - Configures CORS, lowercase routing, controllers, Swagger/OpenAPI, and Application Insights.
  - Initializes `FirebaseApp` (from `modularnet-firebase-adminsdk-dev.json` in Development, or the `FIREBASE_ADMIN_SDK` environment variable in non-Development).
  - Configures JWT Bearer authentication against Firebase (`ValidIssuer` and `Audience`).
  - Registers layer services via extension methods:
    - `services.AddInfrastructureServices(configuration)` (`InfrastructureServiceRegistration.cs`)
    - `services.AddBusinessServices(configuration)` (`BusinessServiceRegistration.cs`)
    - `services.AddApiServices(configuration)` (`ApiServiceRegistration.cs`)
- **Middleware Pipeline (`ConfigureMiddleware`):**
  - Swagger UI (Development only)
  - Request localization (`en-GB`)
  - HTTPS redirection
  - `FirebaseAuthenticationMiddleware` and `UserIdExtractionMiddleware`
  - `UseAuthentication()`, `UseRouting()`, `UseCors()`, `UseAuthorization()`, and `UseSerilogRequestLogging()`

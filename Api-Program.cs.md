# Program.cs

## Overview

The `Program.cs` file is the main entry point for the ASP.NET Core Web API application. Utilising the Minimal API hosting model introduced in .NET 6+, it is responsible for bootstrapping the entire application. Its primary roles include:

* Setting up the web application host (`WebApplicationBuilder`).
* Configuring application services and registering them with the built-in Dependency Injection (DI) container.
* Defining the HTTP request processing pipeline by configuring middleware components.

## Key Configuration Areas

This file orchestrates the configuration of various essential aspects of the API:

* **Logging:** Initialises and configures the Serilog logging framework, setting minimum levels, defining output sinks (like the console), and integrating with the ASP.NET Core logging system.
* **Application Settings:** Applies application-wide settings, such as setting the default culture (`en-GB`).
* **Dependency Injection (DI):**
    * Registers built-in ASP.NET Core services required for the API (e.g., CORS, routing, controllers, API explorer, Swagger/OpenAPI documentation).
    * Crucially, it registers the custom interfaces and their implementations defined in the `ModularNet.Business` and `ModularNet.Infrastructure` projects (using the helper function `RegisterDomainServices`). This wires together the application layers according to the ModularNet architecture.
    * Configures `HttpClient` instances for specific services (like the `JwtProvider`).
* **Firebase Integration:** Handles the initialisation of the Firebase Admin SDK, including loading credentials appropriately based on the runtime environment (Development vs. Production).
* **Authentication & Authorisation:** Configures the ASP.NET Core authentication system, specifically setting up JWT Bearer authentication to validate tokens issued by Firebase.
* **External Services Integration:** Registers services for interacting with external platforms like Azure Application Insights for monitoring.
* **Middleware Pipeline:** Defines the sequence in which middleware components process incoming HTTP requests and outgoing responses. This includes configuring:
    * Swagger UI (for development environments).
    * Request localisation.
    * HTTPS redirection.
    * Custom middleware (`FirebaseAuthenticationMiddleware`, `UserIdExtractionMiddleware`).
    * Standard authentication and authorisation middleware.
    * CORS policy enforcement.
    * Request logging via Serilog.

## Structure

The configuration logic within `Program.cs` is organised using local functions (like `ConfigureLogging`, `ConfigureServices`, `ConfigureMiddleware`, `RegisterDomainServices`) for better readability and maintainability. The entire application startup is wrapped in a global `try-catch-finally` block to ensure robust logging during initialisation and shutdown.
# Overview

The `ModularNet.Domain` project represents the **Domain Layer** in the ModularNet architecture.

It contains:

* **Entities:** Plain Old CLR Objects (POCOs) representing the core data models.
* **Request/Response Models:** Data Transfer Objects (DTOs) used for passing data between layers.
* **Enums:** Shared enumeration types providing strongly-typed constants.
* **Custom Exceptions:** Domain-specific exception types for clearer error handling.

Critically, this layer has no **dependencies** on other layers and contains **no behaviour or logic** within its classes.

## Structure and Contents

### 1. `CustomExceptions`

* **Purpose:** Defines custom exception classes that are specific to the application's domain or potential business rule violations. Using custom exceptions allows for more specific error handling higher up in the call stack.
* **Examples:**
    * `EncryptionException.cs`
    * `ValidationException.cs`

### 2. `Entities`

* **Purpose:** Contains the core data model classes (entities) that represent the fundamental concepts of the application. These are typically POCOs focused on holding data.
* **Examples:**
    * `User.cs`: Represents an application user.
    * `UserSetting.cs`: Represents a specific setting for a user.
    * `ModularNetAudit.cs`: Represents an audit log entry.
    * `ModularNetEmail.cs`: Represents an email record.
    * `ModularNetLog.cs`: Represents a structured log entry.
    * `AppSettings.cs`: Represents the structure of application settings.
    * `BaseEntity.cs`: A base class providing common properties like an `Id`.
    * `InMemoryCacheItem.cs`: Represents an item stored in the in-memory cache.
    * `NewModularNetEmail.cs`: A model for creating emails.
    * `UserSettingDto.cs`: An explicit Data Transfer Object related to user settings.

### 3. `Enums`

* **Purpose:** Defines enumeration types used across the application to represent fixed sets of named constants, improving code readability and type safety.
* **Examples:**
    * `AuditType.cs` (e.g., Login)
    * `CacheType.cs` (e.g., InMemory, Redis)

### 4. `Requests`

* **Purpose:** Contains classes, often DTOs, specifically designed to carry data for requests between layers – typically from the API controllers (`ModularNet.Api`) to the Business Logic layer (`ModularNet.Business`). These classes define the expected structure of input data for specific operations.
* **Examples:**
    * `SignUpUserRequest.cs`
    * `SignInUserRequest.cs`
    * `VerifyEmailRequest.cs`
    * `CreateOrUpdateUserSettingsRequest.cs`
    * `WriteLogRequest.cs`
    * `LogoutRequest.cs`
    * *(Many others related to Auth and User operations)*

## Key Characteristics

* **Data-Focused:** Primarily defines the shape and structure of data (Entities, DTOs).
* **Low Complexity:** Classes contain properties, often with minimal logic (getters/setters only).
* **Central Dependency:** This project is referenced by `ModularNet.Api`, `ModularNet.Business`, and `ModularNet.Infrastructure`, but it does not reference them.
* **Shared Language:** Provides the common vocabulary (Entities, Enums) used throughout the application.

## Role in ModularNet Architecture

The Domain layer is the heart of the application, defining *what* the application is about. By keeping it clean, dependency-free, and focused on data structures, it ensures a stable core that other layers can build upon consistently.
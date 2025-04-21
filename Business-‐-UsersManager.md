# Overview

The `UsersManager` class, implemented in the `ModularNet.Business.Implementations` namespace, is a core service within the Business Logic layer. It implements the `IUsersManager` interface and encapsulates the primary business logic related to managing user data within the ModularNet application's database. This includes user registration (local profile creation/syncing), retrieving user information, updating user status (login dates, verification, activation), and coordinating with other services like authentication, encryption, auditing, and email.

# Dependencies

This manager coordinates multiple services, injected via its constructor, reflecting its central role:

* `IUsersRepository`: Provides data access methods for user entities in the application's database (Infrastructure layer).
* `ILogger<UsersManager>`: For logging manager operations.
* `IEncryptManager`: Used for generating email verification codes and potentially other crypto operations related to users.
* `IEmailServiceManager`: Used to trigger sending emails, like the email verification message.
* `IAuditsManager`: Used to record audit trail events, such as user logins.
* `IAuthenticationService`: Interacts with the external authentication provider (Firebase) for operations initiated from the backend.
* `IAppSettingsManager`: Provides access to application settings.

# Responsibilities & Methods

### User Registration & Syncing

* **`async Task<Guid> RegisterUserInModularNet(RegisterUserRequest registerUserRequest)`**:
    * **Purpose:** Creates a new user profile in the application's local database or updates the `UserOid` (Firebase ID) if a user with that email exists but lacks one (a potential legacy or specific sync scenario). This is often called after successful authentication via Firebase, especially with external providers or potentially mobile app flows.
    * **Mechanism:**
        1. Checks if a user exists by email via the repository.
        2. Handles a specific case: If user exists but `UserOid` is null, updates the `UserOid` and returns the existing user's ID.
        3. If creating a new user: Maps `RegisterUserRequest` to a `User` entity, sets `IsEnabled` to true, generates a new `Guid` for the ID, generates an `InitializationVector` (for potential future use), sets timestamps, and generates an encrypted/encoded `EmailVerificationCode` using `IEncryptManager`.
        4. Saves the new `User` entity via `_usersRepository.RegisterUser`.
        5. If the user's email isn't already marked as verified (e.g., they didn't sign up via Google which might pre-verify), it triggers the sending of a verification email using `_emailServiceManager.PrepareEmailVerificationEmailAndSend`.
        6. Returns the internal `Id` (Guid) of the created or updated user.

### User Retrieval

* **`async Task<User?> GetUserByEmail(string email)`**:
    * **Purpose:** Retrieves the full user profile from the local database based on the user's email address.
    * **Mechanism:** Delegates directly to `_usersRepository.GetUserByEmail`.
* **`async Task<User?> GetUserById(Guid userId)`**:
    * **Purpose:** Retrieves the full user profile from the local database based on the user's internal application ID (Guid).
    * **Mechanism:** Delegates directly to `_usersRepository.GetUserById`.
* **`async Task<Guid> GetUserIdByEmail(string emailFromToken)`**:
    * **Purpose:** Retrieves just the internal application ID (Guid) for a user based on their email address.
    * **Mechanism:** Delegates directly to `_usersRepository.GetUserIdByEmail`.

### User Status & Activity Updates

* **`async Task LoginUser(UserSignInRequest userSignInRequest)`**:
    * **Purpose:** Records activity related to a user login *after* authentication has succeeded.
    * **Mechanism:**
        1. Creates an audit entry (`AuditType.Login`) using `_auditsManager.WriteAuditToDb`.
        2. Updates the user's last login timestamp via `_usersRepository.UpdateUserLoginDate`.
* **`async Task SetUserEmailAsVerified(Guid userId)`**:
    * **Purpose:** Marks the user's email address as verified in the local database.
    * **Mechanism:** Delegates directly to `_usersRepository.SetUserEmailAsVerified`.
* **`async Task SetTermsAndConditionsAsAccepted(Guid userId)`**:
    * **Purpose:** Records the timestamp when a user accepted terms and conditions.
    * **Mechanism:** Delegates directly to `_usersRepository.SetTermsAndConditionsAsAccepted`.
* **`async Task DeactivateAccount(Guid userId)`**:
    * **Purpose:** Marks the user's account as inactive/disabled in the local database.
    * **Mechanism:** Delegates directly to `_usersRepository.DeactivateAccount`.
* **`async Task EnableUser(Guid userId)`**:
    * **Purpose:** Marks the user's account as active/enabled in the local database.
    * **Mechanism:** Delegates directly to `_usersRepository.EnableUser`.
* **`async Task UpdateUserOid(Guid userId, string? userOid)`**:
    * **Purpose:** Updates the `UserOid` field (typically the Firebase User ID) for a user in the local database.
    * **Mechanism:** Delegates directly to `_usersRepository.UpdateUserOid`.

### Backend-Initiated Firebase Operations (Potentially Fallbacks)

* **`async Task<string?> RegisterUserInFirebase(string email, string password)`**:
    * **Purpose:** Provides a way for the backend to directly register a user in Firebase Authentication (e.g., if frontend registration isn't used or as a fallback).
    * **Mechanism:** Delegates to `_authenticationService.RegisterAsync`.
* **`async Task<string?> LoginUserInFirebase(string email, string password)`**:
    * **Purpose:** Provides a way for the backend to directly authenticate a user against Firebase and get a token.
    * **Mechanism:** Retrieves settings via `_appSettingsManager` and delegates to `_authenticationService.GetJwtTokenFromFirebaseAsync`.

## Role in ModularNet Architecture

`UsersManager` is a key service in the **Business Logic layer**. It encapsulates most operations related to the application's internal user representation. It orchestrates data flow between the API controllers, the user database (`IUsersRepository`), and other relevant services (`IEncryptManager`, `IEmailServiceManager`, `IAuditsManager`, `IAuthenticationService`), enforcing business rules and workflows associated with user management.
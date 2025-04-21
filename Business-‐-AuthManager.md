# Overview

The `AuthManager` class, located in the `ModularNet.Business.Implementations` namespace, is a central component in the business logic layer responsible for orchestrating various authentication-related processes. It implements the `IAuthManager` interface and coordinates interactions between Firebase authentication services, user management, caching, email services, and application settings.

# Dependencies

This manager coordinates several other services, injected via its constructor:

* `ILogger<AuthManager>`: For logging operations and errors within the authentication logic.
* `IAuthenticationService`: An interface (likely implemented in the Infrastructure layer) abstracting the direct interactions with the external authentication provider (Firebase).
* `IEmailServiceManager`: Handles the business logic for preparing and sending emails (like password reset emails).
* `ICacheManager`: Provides access to caching functionalities (used here for clearing cache on logout).
* `IUsersManager`: Manages business logic related to user data within the application's own database.
* `IAppSettingsManager`: Provides access to application settings, including necessary configurations like Firebase API keys.

# Responsibilities & Methods

The `AuthManager` provides the following functionalities:

* **`async Task<string?> RegisterUserInFirebase(string email, string password)`**
    * **Purpose:** Registers a new user directly in the Firebase Authentication service using email and password.
    * **Mechanism:** Delegates the registration task to `_authenticationService.RegisterAsync`. Logs errors if they occur. Returns the unique Firebase User ID (`Uid`) upon success.

* **`async Task<string?> LoginUserInFirebase(string email, string password)`**
    * **Purpose:** Authenticates a user against Firebase using email/password and retrieves a short-lived Firebase JWT access token.
    * **Mechanism:** Fetches necessary configuration (Firebase API Key) via `_appSettingsManager`, then delegates the login and token retrieval to `_authenticationService.GetJwtTokenFromFirebaseAsync`. Logs errors. Returns the JWT access token string.

* **`async Task<bool> VerifyAuthenticationInFirebase(string accessToken)`**
    * **Purpose:** Validates a given Firebase JWT access token to ensure it's authentic and not expired.
    * **Mechanism:** Delegates the verification call to `_authenticationService.VerifyAuthenticationInFirebase`.

* **`async Task LogoutFromFirebase(string uId)`**
    * **Purpose:** Performs logout operations specific to Firebase for the given Firebase User ID (`Uid`). This might involve actions like revoking refresh tokens if applicable through the `IAuthenticationService`.
    * **Mechanism:** Delegates the call to `_authenticationService.LogoutAsync`.

* **`async Task ResetPasswordInFirebase(string email)`**
    * **Purpose:** Initiates the password reset flow for a user via Firebase.
    * **Mechanism:**
        1. Calls `_authenticationService.GeneratePasswordResetLinkAsync` to get a password reset link from Firebase.
        2. Passes the user's email and the generated link to `_emailServiceManager.PreparePasswordResetEmailAndSend` to compose and send the password reset email to the user.

* **`async Task<IEnumerable<string>> GetProviders(string uid)`**
    * **Purpose:** Determines which authentication methods (e.g., "password", "google.com") are linked to a specific Firebase User ID (`Uid`).
    * **Mechanism:** Delegates the call to `_authenticationService.GetProviders`.

* **`async Task ClearCache(string userId)`**
    * **Purpose:** Clears specific cached items related to a user, typically called during logout.
    * **Mechanism:** Constructs a cache key (`$"{userId}-psw"`) and calls `_cacheManager.RemoveFromCache` targeting the `InMemory` cache.

* **`async Task<string> GetUserToken(string email)`**
    * **Purpose:** Generates a Firebase *custom* token for a user identified by their email. Custom tokens are often used in specific scenarios, like allowing sign-in from a trusted backend environment or migrating users.
    * **Mechanism:**
        1. Retrieves the application's internal user data (including their Firebase `UserOid`) using `_usersManager.GetUserByEmail`. Throws an exception if the user isn't found locally.
        2. Uses the Firebase Admin SDK (`FirebaseAuth.DefaultInstance.CreateCustomTokenAsync`) via dependency injection or a static instance to create a custom token based on the user's `UserOid`.
        3. Returns the generated custom token string.

# Role in ModularNet Architecture

As a core component of the **Business Logic layer**, `AuthManager` orchestrates authentication flows. It uses interfaces (`IAuthenticationService`, `ICacheManager`, `IEmailServiceManager`, `IUsersManager`, `IAppSettingsManager`) to interact with other parts of the application (Infrastructure implementations or other Business Logic services), encapsulating the sequence and rules of authentication processes like registration, login, password reset, and token verification.
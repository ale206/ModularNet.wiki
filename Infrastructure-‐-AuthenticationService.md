# Overview

The `AuthenticationService` class, found within the `ModularNet.Infrastructure.Implementations` namespace, provides the concrete implementation for interacting with the external **Firebase Authentication** service. It implements the `IAuthenticationService` interface and encapsulates direct calls to the Firebase Admin SDK (`FirebaseAuth.DefaultInstance`) and related authentication components.

This service acts as the bridge between the application's business logic (`AuthManager`) and the Firebase platform for core authentication operations.

# Dependencies

* `IJwtProvider`: An interface (likely also implemented in Infrastructure) responsible for handling the specific logic of obtaining a JWT token from Firebase, potentially by calling its REST API endpoint for email/password sign-in.

# Responsibilities & Methods

This service wraps common Firebase Authentication tasks:

* **`async Task<string?> RegisterAsync(string email, string password)`**
    * **Purpose:** Creates a new user account directly within Firebase Authentication.
    * **Mechanism:** Uses `FirebaseAuth.DefaultInstance.CreateUserAsync`, passing the provided email and password. Returns the unique Firebase User ID (`Uid`) of the newly created user.

* **`async Task<string?> GetJwtTokenFromFirebaseAsync(string email, string password, string apiKey)`**
    * **Purpose:** Authenticates a user against Firebase using email/password and obtains a Firebase ID Token (JWT).
    * **Mechanism:** Delegates the actual token retrieval process to the injected `_jwtProvider.GetJwtTokenFromFirebase`. This likely involves making an HTTP request to the Firebase token endpoint.

* **`async Task<bool> VerifyAuthenticationInFirebase(string accessToken)`**
    * **Purpose:** Validates a Firebase ID Token (JWT) provided by a client.
    * **Mechanism:** Uses `FirebaseAuth.DefaultInstance.VerifyIdTokenAsync` to check the token's signature, expiration, issuer, and audience against the Firebase project configuration. Returns `true` if the token is valid, `false` otherwise.

* **`async Task LogoutAsync(string uid)`**
    * **Purpose:** Initiates logout procedures on the Firebase side for a specific user (`uid`).
    * **Mechanism:** Calls `FirebaseAuth.DefaultInstance.RevokeRefreshTokensAsync`. This invalidates any existing refresh tokens for the user, preventing them from generating new ID tokens without re-authenticating.

* **`async Task<string> GeneratePasswordResetLinkAsync(string email)`**
    * **Purpose:** Requests Firebase Authentication to generate a password reset link for the user associated with the given email. Firebase typically handles sending the email containing this link.
    * **Mechanism:** Calls `FirebaseAuth.DefaultInstance.GeneratePasswordResetLinkAsync` and returns the generated link string.

* **`async Task<IEnumerable<string>> GetProviders(string uid)`**
    * **Purpose:** Retrieves the list of authentication methods (provider IDs like "password", "google.com", etc.) that are linked to the specified Firebase User ID (`uid`).
    * **Mechanism:** Fetches the `UserRecord` using `FirebaseAuth.DefaultInstance.GetUserAsync` and extracts the `ProviderId` from each entry in the `ProviderData` list.

# Role in ModularNet Architecture

As a key component of the **Infrastructure layer**, the `AuthenticationService`:

* Implements the `IAuthenticationService` contract, providing the concrete logic for Firebase interactions.
* Abstracts the details of the Firebase Admin SDK and specific authentication API calls away from the Business Logic layer (`AuthManager`).
* Encapsulates external service communication related to authentication.
# Overview

The `AuthController` is an ASP.NET Core API controller responsible for handling all authentication and user registration-related operations within the ModularNet application. It acts as the interface between HTTP requests and the underlying business logic for authentication and user management.

It utilises Dependency Injection to get instances of necessary services:

* `ILogger<AuthController>`: For logging information and errors.
* `IAuthManager`: Handles business logic related to authentication processes, primarily interacting with Firebase.
* `IUsersManager`: Manages business logic related to user data within the application's database.
* `IEncryptManager`: Used for creating and validating specific access codes in certain flows.

## Endpoints

### 1. Sign Up User

* **Route:** `POST /auth/sign-up`
* **Purpose:** Registers a new user using email and password.
* **Logic:**
    1.  Validates that `TermsAccepted` is true in the request.
    2.  Calls `_authManager.RegisterUserInFirebase` to create the user account in Firebase Authentication.
    3.  Checks if a user with the same email already exists in the local application database using `_usersManager.GetUserByEmail`.
    4.  **If user exists locally:** Updates the existing local user record with the new Firebase User ID (`UserOid`) using `_usersManager.UpdateUserOid`. Returns `201 Created`.
    5.  **If user does not exist locally:** Creates a `RegisterUserRequest` DTO with user details and calls `_usersManager.RegisterUserInModularNet` to save the new user in the application database. Returns `201 Created` with the new local user ID.
    6.  Catches specific `FirebaseAuthException` to return Firebase error messages as `400 Bad Request`.
    7.  Catches general exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 201, 400, 500.

### 2. Sign In User

* **Route:** `POST /auth/sign-in`
* **Purpose:** Authenticates a user with email and password and returns a Firebase access token.
* **Logic:**
    1.  Calls `_authManager.LoginUserInFirebase` to attempt login via Firebase, retrieving an access token.
    2.  If login fails (empty token returned), returns `401 Unauthorized`.
    3.  Retrieves the corresponding user details from the local database using `_usersManager.GetUserByEmail`.
    4.  If the local user isn't found, throws an exception (leading to a `500 Internal Server Error`).
    5.  Calls `_usersManager.LoginUser` to record the login time for the local user.
    6.  Returns the Firebase access token with `200 OK`.
    7.  Catches general exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 401, 500.

### 3. Verify Authentication Token

* **Route:** `POST /auth/verify-authentication`
* **Purpose:** Verifies the validity of a provided Firebase access token. This might be used by frontend applications to check token status without requiring a full login.
* **Logic:**
    1.  Calls `_authManager.VerifyAuthenticationInFirebase` with the access token from the request.
    2.  If the token is invalid, returns `401 Unauthorized`.
    3.  If the token is valid, returns `200 OK`.
    4.  Catches general exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 401, 500.

### 4. Logout User

* **Route:** `POST /auth/logout`
* **Authorization:** Requires prior authentication (`[Authorize]` attribute). The request must include a valid Firebase token.
* **Purpose:** Logs the user out by revoking Firebase tokens and clearing related cache entries.
* **Logic:**
    1.  Calls `_authManager.LogoutFromFirebase` with the Firebase User ID (`Uid`) from the request to handle token revocation/session invalidation in Firebase.
    2.  Retrieves the application's internal User ID from `HttpContext.Items["UserId"]` (populated by `UserIdExtractionMiddleware`). Throws an exception if not found.
    3.  Calls `_authManager.ClearCache` using the internal User ID to clear any relevant cached data (e.g., user ID mapping).
    4.  Returns `200 OK`.
    5.  Catches general exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 401 (if not authorized), 500.

### 5. Sign In With External Provider

* **Route:** `POST /auth/external-provider-signin`
* **Authorization:** Requires prior authentication (`[Authorize]` attribute). Assumes the user has already successfully authenticated with Firebase using an external provider (like Google Sign-In) and the frontend is sending the resulting Firebase token.
* **Purpose:** Handles the application-level sign-in and potential registration for users authenticating via external providers linked to Firebase.
* **Logic:**
    1.  Retrieves the corresponding user details from the local database using `_usersManager.GetUserByEmail`.
    2.  **If user does not exist locally (First time sign-in with this provider):**
        * Parses `FirstName` and `LastName` from the `DisplayName`.
        * Creates a `RegisterUserRequest` DTO.
        * Calls `_usersManager.RegisterUserInModularNet` to register the user in the local database.
    3.  **Always (Registration or subsequent sign-in):**
        * Calls `_usersManager.EnableUser` and `_usersManager.SetUserEmailAsVerified` to update the local user's status.
        * Calls `_usersManager.LoginUser` to record the login time for the local user.
        * Returns the Firebase ID Token (`IdToken` from the request) with `200 OK`.
    4.  Catches general exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 401 (if not authorized), 500.
* **Notes:** Contains `//TODO` comments regarding necessary database refactoring to properly handle multiple sign-in providers per user.

### 6. Get User Token (Via Access Code)

* **Route:** `POST /auth/get-user-token`
* **Purpose:** Allows obtaining a Firebase token for a user using their email and a special "OneAccessCode", bypassing the standard password authentication. This might be used in specific recovery or setup flows.
* **Logic:**
    1.  Validates the provided `OneAccessCode` using `_encryptManager.IsAccessCodeValid`. Returns `400 Bad Request` if invalid.
    2.  Calls `_authManager.GetUserToken` with the user's email to generate/retrieve the Firebase token.
    3.  Returns the token with `200 OK`.
    4.  Catches general exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 400, 500.

### 7. Reset Password (Via Access Code)

* **Route:** `POST /auth/reset-password`
* **Purpose:** Initiates the Firebase password reset flow for a given email, authorized by a special "OneAccessCode".
* **Logic:**
    1.  Validates the provided `OneAccessCode` using `_encryptManager.IsAccessCodeValid`. Returns `400 Bad Request` if invalid.
    2.  Calls `_authManager.ResetPasswordInFirebase` with the user's email to trigger the password reset process in Firebase (which typically sends an email to the user).
    3.  Returns `200 OK`.
    4.  Catches general exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 400, 500.
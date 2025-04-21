# Overview

The `UsersController` is responsible for managing user data stored within the ModularNet application's internal database. It handles operations like retrieving user profiles, registering user details locally (distinct from Firebase authentication registration), and updating user status fields.

All endpoints within this controller require:

* **Authentication:** The request must include a valid authentication token (`[Authorize]`).
* **Specific Scope:** The provided token must contain the scope claim `ModularNet.Api.Access` (`[RequiredScope("ModularNet.Api.Access")]`), ensuring only authorized clients/users can manage user data.

It utilises the following injected services:

* `ILogger<UsersController>`: For logging controller operations and errors.
* `IUsersManager`: Provides the business logic interface for interacting with user data stored in the application's database.

## Endpoints

### 1. Get User By Email

* **Route:** `GET /users`
* **Authorization:** Requires authentication and `ModularNet.Api.Access` scope.
* **Purpose:** Retrieves a user's profile information from the local database based on their email address.
* **Query Parameter:**
    * `email` (string): The email address of the user to retrieve.
* **Logic:**
    1.  Receives the `email` from the query string.
    2.  Calls `_usersManager.GetUserByEmail` to fetch the user data.
    3.  If a user is found, returns `200 OK` with the `User` object in the response body.
    4.  If no user is found for that email, returns `204 No Content`.
    5.  Catches exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200 (with User body), 204, 401, 403, 500.

### 2. Get User By ID

* **Route:** `GET /users/{id}`
* **Authorization:** Requires authentication and `ModularNet.Api.Access` scope.
* **Purpose:** Retrieves a user's profile information from the local database based on their unique internal application ID.
* **Route Parameter:**
    * `id` (string): The GUID identifier of the user to retrieve (passed in the URL path).
* **Logic:**
    1.  Receives the `id` from the route and parses it into a `Guid`.
    2.  Calls `_usersManager.GetUserById` with the `Guid` to fetch the user data.
    3.  If a user is found, returns `200 OK` with the `User` object.
    4.  If no user is found for that ID, returns `204 No Content`.
    5.  Catches exceptions (including parsing errors) and returns `500 Internal Server Error`.
* **Response Codes:** 200 (with User body), 204, 401, 403, 500.

### 3. Register User Locally

* **Route:** `POST /users/register`
* **Authorization:** Requires authentication and `ModularNet.Api.Access` scope.
* **Purpose:** Creates or updates a user record in the application's local database. As noted in the code comments, this might be used particularly by mobile clients where Firebase registration happens separately, and this endpoint syncs/creates the user profile in the backend database.
* **Request Body:** Expects a `RegisterUserRequest` object containing user details (Email, FirstName, LastName, UserOid from Firebase, etc.).
* **Logic:**
    1.  Receives the `RegisterUserRequest` data.
    2.  Calls `_usersManager.RegisterUserInModularNet` to handle the logic of either creating a new user record or updating an existing one based on the provided data.
    3.  Returns `201 Created` with the internal application User ID (Guid) of the created/updated user.
    4.  Catches exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 201 (with Guid body), 401, 403, 500.
* **Notes:** Contains a `//TODO: Create URI` comment, indicating the `Location` header for the `Created` response is not yet implemented.

### 4. Log User Sign-In Activity

* **Route:** `POST /users/login`
* **Authorization:** Requires authentication and `ModularNet.Api.Access` scope.
* **Purpose:** Records the time and potentially other details of a user sign-in event in the local database. This is separate from the authentication process itself.
* **Request Body:** Expects a `UserSignInRequest` object, likely containing the user's internal `Id` and `AuthenticatedOn` timestamp.
* **Logic:**
    1.  Receives the `UserSignInRequest` data.
    2.  Calls `_usersManager.LoginUser` to update the user's record with the sign-in information (e.g., updating a `LastLoginDate`).
    3.  Returns `200 OK`.
    4.  Catches exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 401, 403, 500.

### 5. Accept Terms and Conditions

* **Route:** `POST /users/terms/accept`
* **Authorization:** Requires authentication and `ModularNet.Api.Access` scope.
* **Purpose:** Marks the currently authenticated user's record in the local database as having accepted the terms and conditions.
* **Logic:**
    1.  Retrieves the internal User ID of the currently authenticated user from `HttpContext.Items["UserId"]` (populated by `UserIdExtractionMiddleware`). Throws an exception if the User ID is not found in the context.
    2.  Parses the retrieved ID into a `Guid`.
    3.  Calls `_usersManager.SetTermsAndConditionsAsAccepted` with the User ID.
    4.  Returns `200 OK`.
    5.  Catches exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 401, 403, 500.

### 6. Deactivate Account

* **Route:** `POST /users/deactivate-account`
* **Authorization:** Requires authentication and `ModularNet.Api.Access` scope.
* **Purpose:** Marks the currently authenticated user's account as inactive or disabled in the local database.
* **Logic:**
    1.  Retrieves the internal User ID of the currently authenticated user from `HttpContext.Items["UserId"]`. Throws an exception if not found.
    2.  Parses the ID into a `Guid`.
    3.  Calls `_usersManager.DeactivateAccount` with the User ID.
    4.  Returns `200 OK`.
    5.  Catches exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 401, 403, 500.

### 7. Enable User Account

* **Route:** `POST /users/enable`
* **Authorization:** Requires authentication and `ModularNet.Api.Access` scope.
* **Purpose:** Marks the currently authenticated user's account as active or enabled in the local database. This might be used after email verification or if an account was previously deactivated.
* **Logic:**
    1.  Retrieves the internal User ID of the currently authenticated user from `HttpContext.Items["UserId"]`. Throws an exception if not found.
    2.  Parses the ID into a `Guid`.
    3.  Calls `_usersManager.EnableUser` with the User ID.
    4.  Returns `200 OK`.
    5.  Catches exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 401, 403, 500.
# Overview

The `UsersRepository` class, found within the `ModularNet.Infrastructure.Implementations` namespace, is the primary data access component for managing `User` entities within the application's database. It implements the `IUsersRepository` interface and handles all Create, Read, and Update operations (CRUD, though deletes appear to be handled via an `is_enabled` flag rather than permanent deletion or a `deleted_on` timestamp for most operations).

This repository encapsulates all direct SQL interactions related to user data.

# Dependencies

* `IDbConnectionFactory`: Used to obtain database connections and connection strings.
* `ILogger<UsersRepository>`: For logging repository operations.

# Responsibilities & Methods

The repository provides methods for various user data operations:

## Retrieval Methods

* **`async Task<User?> GetUserByEmail(string userEmail)`**:
    * Fetches a single, active (`deleted_on IS NULL`) user record matching the provided `userEmail`. Uses Dapper's `QueryFirstOrDefaultAsync<User>`. Returns the `User` object or `null` if not found.
* **`async Task<User?> GetUserById(Guid userId)`**:
    * Fetches a single, active user record matching the provided internal `userId` (Guid). Uses Dapper's `QueryFirstOrDefaultAsync<User>`. Returns the `User` object or `null` if not found.
* **`async Task<Guid> GetUserIdByEmail(string emailFromToken)`**:
    * Fetches only the internal `Id` (Guid) of an active user matching the provided email. Uses Dapper's `QueryFirstOrDefaultAsync<Guid>`. Returns the `Guid` or `Guid.Empty`.
* **`async Task<bool> CheckIfKycVerified(Guid userId)`**:
    * Checks the `is_verified_with_kyc` status for a specific user ID. Uses Dapper's `QueryFirstOrDefaultAsync<bool>`.
* **`async Task<int> GetRegisteredUsersNumber()`**:
    * Counts the number of active users whose email is verified (`is_email_verified = 1 AND deleted_on IS NULL`). Uses Dapper's `ExecuteScalarAsync<int>`.

## Creation & Update Methods

* **`async Task RegisterUser(User user)`**:
    * Inserts a new record into the `user` table using details from the provided `User` object. Sets `is_subscriptions_password_set` to `false` and `is_enabled` to `true` during insertion. Uses Dapper's `ExecuteAsync`.
* **`async Task UpdateUserLoginDate(Guid userId, DateTime userAuthenticatedOn)`**:
    * Updates the `authenticated_on` and `modified_on` fields for the specified `userId`. Uses Dapper's `ExecuteAsync`.
* **`async Task UpdateDocumentExpirationAndCompleteProcess(Guid userId, DateTime documentExpiresOn)`**:
    * Updates KYC-related fields: sets `document_expires_on`, marks `is_verified_with_kyc` as true (1), and updates `modified_on` for the specified `userId`. Uses Dapper's `ExecuteAsync`.
* **`async Task SetSubscriptionsPassword(Guid userId, bool isSubscriptionPasswordSet)`**:
    * Updates the `is_subscriptions_password_set` flag and `modified_on` timestamp for the specified `userId`. Uses Dapper's `ExecuteAsync`.
* **`async Task SetUserEmailAsVerified(Guid userId)`**:
    * Updates the user record to set `is_email_verified` to `true`, ensures `is_enabled` is `true`, and updates `modified_on` for the specified `userId`. Uses Dapper's `ExecuteAsync`.
* **`async Task EnableUser(Guid userId)`**:
    * Updates the user record to set `is_enabled` to `true` and updates `modified_on` for the specified `userId`. Uses Dapper's `ExecuteAsync`.
* **`async Task UpdateUserOid(Guid userId, string? userOid)`**:
    * Updates the `user_oid` (Firebase User ID) field and `modified_on` timestamp for the specified `userId`. Uses Dapper's `ExecuteAsync`.
* **`async Task SetTermsAndConditionsAsAccepted(Guid userId)`**:
    * Updates the `terms_and_conditions_accepted_on` timestamp to the current time, ensures `is_enabled` is `true`, and updates `modified_on` for the specified `userId`. Uses Dapper's `ExecuteAsync`.
* **`async Task DeactivateAccount(Guid userId)`**:
    * Deactivates the user account by setting the `is_enabled` flag to `false` and updating `modified_on`. *(Note: The XML comment indicates this is preferred over setting `deleted_on` to avoid issues with retrieving user info by email during subsequent authentication attempts).* Uses Dapper's `ExecuteAsync`.

# Role in ModularNet Architecture

As a critical component of the **Infrastructure layer**, the `UsersRepository`:

* Implements the `IUsersRepository` contract, providing all necessary database operations for the `User` entity.
* Encapsulates all SQL queries and direct database interactions related to users.
* Abstracts the underlying persistence mechanism away from the Business Logic layer (`UsersManager`).
* Relies on `IDbConnectionFactory` for obtaining database connections.
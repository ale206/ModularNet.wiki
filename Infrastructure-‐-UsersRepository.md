# `UsersRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `IUsersRepository` for all MySQL persistence operations on the `user` table using Dapper. Registered in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IDbConnectionFactory`, `ILogger<UsersRepository>`

## Methods

- **`Task<User?> GetUserByEmail(string userEmail)`**: Fetches an active (`deleted_on IS NULL`) user by email.
- **`Task<User?> GetUserById(Guid userId)`**: Fetches an active user by `Guid` ID.
- **`Task<Guid> GetUserIdByEmail(string emailFromToken)`**: Fetches the internal `Guid` ID of an active user by email.
- **`Task<bool> CheckIfKycVerified(Guid userId)`**: Checks `is_verified_with_kyc` for `userId`.
- **`Task<int> GetRegisteredUsersNumber()`**: Counts active users with `is_email_verified = 1`.
- **`Task RegisterUser(User user)`**: Inserts a new record into the `user` table.
- **`Task UpdateUserLoginDate(Guid userId, DateTime userAuthenticatedOn)`**: Updates `authenticated_on` and `modified_on`.
- **`Task UpdateDocumentExpirationAndCompleteProcess(Guid userId, DateTime documentExpiresOn)`**: Sets `document_expires_on` and `is_verified_with_kyc = 1`.
- **`Task SetSubscriptionsPassword(Guid userId, bool isSubscriptionPasswordSet)`**: Updates `is_subscriptions_password_set`.
- **`Task SetUserEmailAsVerified(Guid userId)`**: Sets `is_email_verified = true` and `is_enabled = true`.
- **`Task EnableUser(Guid userId)`**: Sets `is_enabled = true`.
- **`Task UpdateUserOid(Guid userId, string? userOid)`**: Updates `user_oid`.
- **`Task SetTermsAndConditionsAsAccepted(Guid userId)`**: Sets `terms_and_conditions_accepted_on` to UTC now and `is_enabled = true`.
- **`Task DeactivateAccount(Guid userId)`**: Sets `is_enabled = false`.

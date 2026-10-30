# `UsersManager` (`ModularNet.Business.Implementations`)

Implements `IUsersManager` and encapsulates business logic for user registration, login auditing, status updates, and retrieval. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `IUsersRepository`, `ILogger<UsersManager>`, `IEncryptManager`, `IEmailServiceManager`, `IAuditsManager`, `IAuthenticationService`, `IAppSettingsManager`, `IUnitOfWork`

## Methods

- **`Task<Guid> RegisterUserInModularNet(RegisterUserRequest registerUserRequest)`**: Updates `UserOid` if the user already exists without one; otherwise creates a `User` with a new `Guid`, IV (`_encryptManager.GenerateInitializationVector`), and verification code (`_encryptManager.GenerateEmailVerificationCode`), saves via `_usersRepository.RegisterUser`, and sends a verification email if `IsEmailVerified` is `false`.
- **`Task LoginUser(UserSignInRequest userSignInRequest)`**: Coordinates an atomic transaction via `_unitOfWork`: writes a `Login` audit via `_auditsManager.WriteAuditToDb` and updates the user's login timestamp via `_usersRepository.UpdateUserLoginDate`, rolling back on error.
- **`Task<User?> GetUserByEmail(string email)`**: Retrieves a user by email via `_usersRepository.GetUserByEmail`.
- **`Task<User?> GetUserById(Guid userId)`**: Retrieves a user by ID via `_usersRepository.GetUserById`.
- **`Task<Guid> GetUserIdByEmail(string emailFromToken)`**: Retrieves a user's `Guid` by email via `_usersRepository.GetUserIdByEmail`.
- **`Task SetUserEmailAsVerified(Guid userId)`**: Marks email as verified via `_usersRepository.SetUserEmailAsVerified`.
- **`Task SetTermsAndConditionsAsAccepted(Guid userId)`**: Records terms acceptance via `_usersRepository.SetTermsAndConditionsAsAccepted`.
- **`Task DeactivateAccount(Guid userId)`**: Deactivates the account via `_usersRepository.DeactivateAccount`.
- **`Task EnableUser(Guid userId)`**: Enables the user via `_usersRepository.EnableUser`.
- **`Task UpdateUserOid(Guid userId, string? userOid)`**: Updates the Firebase `UserOid` via `_usersRepository.UpdateUserOid`.
- **`Task<string?> RegisterUserInFirebase(string email, string password)`**: Registers a user in Firebase via `_authenticationService.RegisterAsync`.
- **`Task<string?> LoginUserInFirebase(string email, string password)`**: Authenticates a user in Firebase via `_authenticationService.GetJwtTokenFromFirebaseAsync`.

# Unit Tests (`ModularNet.UnitTests`)

The `ModularNet.UnitTests` project verifies `ModularNet.Business` managers in isolation using **xUnit** and **Moq**.

For mandatory test naming conventions and helper rules, see [Coding Standards — Section 4 (Tests)](https://github.com/ale206/ModularNet/blob/main/coding-standards.md#4-tests).

## Structure

- **Test Classes (`*ManagerTests.cs`):**
  - `UsersManagerTests.cs`: Tests user registration, login, and retrieval in `UsersManager`.
  - `CacheManagerTests.cs`: Tests in-memory and Redis cache routing in `CacheManager`.
  - `EncryptManagerTests.cs`: Tests AES encryption/decryption, hashing, and verification codes in `EncryptManager`.
- **Test Data Helpers (`Helpers/`):**
  - `UsersHelper.GetUser()`: Returns a populated `User` instance so tests only override properties relevant to the case under test.
  - `AppSettingsHelper.GetAppSettings()`: Returns a populated `AppSettings` instance for unit tests.

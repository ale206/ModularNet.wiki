# Overview

The `ModularNet.UnitTests` project contains **unit tests** for the ModularNet application. The primary goal of unit testing is to verify that individual components (typically single classes or methods) of the application work correctly **in isolation**.

Unlike integration tests (found in `ModularNet.IntegrationTests`), unit tests do not rely on external dependencies like databases, file systems, network services (e.g., Firebase APIs, Azure services), or even other application layers working correctly. They focus solely on the logic within the specific unit being tested.

## Testing Approach & Tools

The unit testing strategy employs the following:

1.  **Test Framework:** Uses **xUnit.net**, indicated by the `[Fact]` attribute on test methods and the likely use of `Assert` methods (e.g., `Assert.NotNull`).
2.  **Target Layer:** Primarily focuses on testing classes within the **Business Logic layer** (e.g., `UsersManager`, `CacheManager`, `EncryptManager`), as this layer contains the bulk of the application's core logic and business rules. Components from other layers (like Helpers in Shared or potentially specific logic in Infrastructure) could also be unit tested.
3.  **Dependency Mocking:** Relies heavily on **mocking** to isolate the class under test from its dependencies.
    * **Moq Library:** Uses the **Moq** library (`using Moq;`) to create mock objects for interfaces injected into the class being tested.
    * **Isolation:** For example, when testing `UsersManager`, all its dependencies (`IUsersRepository`, `IAppSettingsManager`, `IEncryptManager`, etc.) are provided as `Mock<IDependency>` instances.
    * **Controlled Behavior:** Mocks are configured using `Setup()` methods to return specific values (`ReturnsAsync`, `Returns`) or simulate actions when their methods are called by the class under test, *without* executing the real dependency's code.
    * **Verification:** Mocks allow verifying that the class under test interacted with its dependencies as expected using `Verify()` (e.g., checking if a repository method was called exactly once).
4.  **Test Structure (Arrange-Act-Assert):** Test methods follow the standard AAA pattern:
    * **Arrange:** Set up the test scenario. This involves:
        * Creating mock objects for all dependencies.
        * Setting up specific mock behaviors needed for the test case (`_usersRepositoryMock.Setup(...)`).
        * Instantiating the *real* class under test, injecting the `.Object` properties of the mock dependencies (e.g., `new UsersManager(_usersRepositoryMock.Object, ...)`).
        * Preparing any input data, often using helper methods (see below).
    * **Act:** Execute the single method on the class under test that is being verified (e.g., `await usersManager.GetUserByEmail(...)`).
    * **Assert:** Verify the outcome of the `Act` step. This includes:
        * Checking return values using `Assert` methods (`Assert.NotNull`, `Assert.Equal`, etc.).
        * Verifying interactions with mock dependencies using `mock.Verify(...)`.
5.  **Test Helpers:** Utilizes helper classes (e.g., `UsersHelper`, `AppSettingsHelper`) located in the `Helpers` folder within the test project.
    * **Purpose:** These static classes provide reusable methods to create test data (`UsersHelper.GetUser()`) or potentially common mock setups, simplifying the Arrange phase of tests and reducing code duplication across different test files.

## Project Structure

The project organizes tests by the component they are testing:

* **Test Classes:** Named after the class under test, with a `Tests` suffix (e.g., `UsersManagerTests.cs`).
* **Helpers Folder:** Contains static helper classes for creating test data or common setups.
* **(Other Files):** May include global using directives (`Usings.cs`) or other test-related infrastructure.

## Benefits

This unit testing approach provides several advantages:

* **Isolation:** Confirms the logic of individual classes works correctly independent of others.
* **Speed:** Unit tests execute very quickly because they don't involve slow external I/O operations.
* **Maintainability:** Pinpoints failures to specific units, making debugging easier.
* **Regression Prevention:** Helps ensure that changes don't break existing functionality.
* **Design Guidance:** Encourages writing decoupled, testable code following SOLID principles.
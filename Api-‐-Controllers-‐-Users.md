# `UsersController` (`ModularNet.Api.Controllers`)

Manages user profiles and status in the ModularNet database. All endpoints require `[Authorize]` and `[RequiredScope("ModularNet.Api.Access")]`.

**Dependencies:** `ILogger<UsersController>`, `IUsersManager`

## Endpoints

| Method & Route | Description |
|---|---|
| `GET /users?email={email}` | Returns `User` by email via `_usersManager.GetUserByEmail` (`200 OK` or `204 No Content`). |
| `GET /users/{id}` | Returns `User` by GUID via `_usersManager.GetUserById` (`200 OK` or `204 No Content`). |
| `POST /users/register` | Registers or updates a user in the local database via `_usersManager.RegisterUserInModularNet`. |
| `POST /users/login` | Records login audit and timestamp via `_usersManager.LoginUser`. |
| `POST /users/terms/accept` | Marks terms and conditions as accepted for the current user (`HttpContext.Items["UserId"]`). |
| `POST /users/deactivate-account` | Deactivates the current user's account via `_usersManager.DeactivateAccount`. |
| `POST /users/enable` | Enables the current user's account via `_usersManager.EnableUser`. |

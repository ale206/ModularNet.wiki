# Overview

The `LogsController` provides an endpoint specifically designed to allow authorised clients to submit log entries to be stored by the application. This could be used for logging events from client applications or specific scenarios where direct logging via this API is desired.

It uses Dependency Injection for its services:

* `ILogger<LogsController>`: For logging within the controller itself.
* `ILogsManager`: Provides the business logic interface for handling and persisting log entries (e.g., writing to a database).

**Crucially, access to this controller is restricted.** It requires:

* **Authentication:** The request must include a valid authentication token (`[Authorize]`).
* **Specific Scope:** The provided token must contain the scope claim `ModularNet.Api.Access` (`[RequiredScope("ModularNet.Api.Access")]`). This ensures only clients/users with explicit permission can write logs via this endpoint. This feature leverages the `Microsoft.Identity.Web.Resource` library for scope validation.

## Endpoints

### 1. Write Log

* **Route:** `POST /logs`
* **Authorization:** Requires authentication and the `ModularNet.Api.Access` scope.
* **Purpose:** Accepts log data submitted in the request body and passes it to the `ILogsManager` for persistence.
* **Request Body:** Expects a JSON object matching the `WriteLogRequest` structure, containing details like:
    * `LogException` (string, optional)
    * `LogLevel` (e.g., Information, Warning, Error)
    * `LogMessage` (string)
    * `LogProperties` (likely a dictionary or complex type for structured properties)
    * `LogTimeStamp` (DateTime)
* **Logic:**
    1.  Receives the `WriteLogRequest` data from the request body.
    2.  Maps the data from the request object into a `ModularNetLog` domain entity.
    3.  Calls the `_logsManager.WriteLogToDb` method, passing the populated `ModularNetLog` object. The manager handles the actual saving of the log entry (presumably to a database).
    4.  If the manager method completes successfully, returns `200 OK`.
    5.  Catches any exceptions during the process, logs them, and returns a `500 Internal Server Error`.
* **Response Codes:** 200, 401 (Unauthorized), 403 (Forbidden - authenticated but missing scope), 500.
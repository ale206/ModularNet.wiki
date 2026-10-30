# `LogsController` (`ModularNet.Api.Controllers`)

Allows authorized clients to persist application log entries.

**Dependencies:** `ILogger<LogsController>`, `ILogsManager`

## Endpoints

| Method & Route | Auth | Description |
|---|---|---|
| `POST /logs` | `[Authorize]`, `[RequiredScope("ModularNet.Api.Access")]` | Maps `WriteLogRequest` to `ModularNetLog` and writes to the database (with 5-minute deduplication) via `_logsManager.WriteLogToDb`. |

# `LogsManager` (`ModularNet.Business.Implementations`)

Implements `ILogsManager` to persist application logs with in-memory deduplication. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `ILogsRepository`, `ICacheManager`

## Methods

- **`Task WriteLogToDb(ModularNetLog modularNetLog)`**: Checks `CacheType.InMemory` for `modularNetLog.LogMessage`. If not seen within the last 5 minutes (300 seconds), caches the message key and writes the log entry to the database via `_logsRepository.WriteLogToDb`.

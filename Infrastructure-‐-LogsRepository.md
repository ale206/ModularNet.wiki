# `LogsRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `ILogsRepository` to persist application logs in MySQL using Dapper. Registered in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IDbConnectionFactory`, `ILogger<LogsRepository>`

## Methods

- **`Task WriteLogToDb(ModularNetLog modularNetLog)`**: Inserts a record into the `modularNet_logs` table (`id`, `log_timestamp`, `log_level`, `log_message`, `log_exception`, `log_properties`).

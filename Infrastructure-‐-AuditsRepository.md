# `AuditsRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `IAuditsRepository` to persist audit records in MySQL using Dapper. Registered in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IDbConnectionFactory`, `ILogger<AuditsRepository>`

## Methods

- **`Task WriteAuditToDb(ModularNetAudit modularNetAudit)`**: Inserts a record into the `modularNet_audits` table (`audit_timestamp`, `user_id`, `audit_type`, `meta`).

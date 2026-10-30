# `AuditsManager` (`ModularNet.Business.Implementations`)

Implements `IAuditsManager` to record application audit events. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `IAuditsRepository`

## Methods

- **`Task WriteAuditToDb(ModularNetAudit modularNetAudit)`**: Delegates persisting the `ModularNetAudit` record to `_auditsRepository.WriteAuditToDb`.

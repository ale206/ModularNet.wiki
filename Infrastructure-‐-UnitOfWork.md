# Infrastructure — UnitOfWork

`UnitOfWork` implements `IUnitOfWork` in `ModularNet.Infrastructure` to coordinate database transactions across repositories in a single scoped request without distributed transaction (MSDTC) escalation.

## Interface

`IUnitOfWork` is consumed by Business managers and intentionally hides low-level database connection details:
- `Task BeginTransaction()`: Starts a new database transaction via `IDbConnectionFactory`.
- `Task Commit()`: Commits and disposes the active transaction.
- `Task Rollback()`: Rolls back and disposes the active transaction.

## Registration

Registered as `Scoped` in `InfrastructureServiceRegistration.cs`:

```csharp
services.AddScoped<IUnitOfWork, UnitOfWork>();
```

## Pattern Usage

### Business Layer Coordination
```csharp
await _unitOfWork.BeginTransaction();
try
{
    await _auditsManager.WriteAuditToDb(modularNetAudit);
    await _usersRepository.UpdateUserLoginDate(userId, authenticatedOn);
    await _unitOfWork.Commit();
}
catch
{
    await _unitOfWork.Rollback();
    throw;
}
```

### Repository Integration
Repositories inject `IDbConnectionFactory` and execute queries using the shared scoped connection and active transaction:
```csharp
var dbConnection = await _dbConnectionFactory.GetConnection();
await dbConnection.ExecuteAsync(sql, param, transaction: _dbConnectionFactory.CurrentDbTransaction);
```

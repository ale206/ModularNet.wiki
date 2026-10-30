# Infrastructure — UnitOfWork

`UnitOfWork` implements `IUnitOfWork` in `ModularNet.Infrastructure` to coordinate database connections and transactions across repositories in a single scoped request without distributed transaction (MSDTC) escalation.

## Interface

`IUnitOfWork` inherits `IDisposable` and `IAsyncDisposable`, exposing:
- `Task<IDbConnection> GetConnection()`: Lazily obtains an open `DbConnection` from `IDbConnectionFactory`.
- `IDbTransaction? Transaction { get; }`: Returns the active transaction, or `null` when running in autocommit mode.
- `Task BeginTransaction()`: Starts a new database transaction.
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
Repositories inject `IUnitOfWork` and pass `transaction: _unitOfWork.Transaction` to Dapper queries:
```csharp
var connection = await _unitOfWork.GetConnection();
await connection.ExecuteAsync(sql, param, transaction: _unitOfWork.Transaction);
```

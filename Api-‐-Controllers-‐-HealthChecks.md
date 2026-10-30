# `HealthChecksController` (`ModularNet.Api.Controllers`)

Provides health check endpoints for the API, database, in-memory cache, and Redis cache.

**Dependencies:** `ILogger<HealthChecksController>`, `IHealthChecksManager`, `ICacheManager`

## Endpoints

| Method & Route | Auth | Description |
|---|---|---|
| `GET /healthchecks` | Public | Basic liveness check returning `200 OK`. |
| `GET /healthchecks/db` | Public | Verifies database connectivity via `_healthChecksManager.CheckDbConnection`. |
| `GET /healthchecks/memory-cache` | Public | Tests reading and writing `"cachedItem"` in `CacheType.InMemory` via `_cacheManager`. |
| `GET /healthchecks/redis-cache` | Public | Tests reading and writing `"cachedItem"` in `CacheType.Redis` via `_cacheManager`. |

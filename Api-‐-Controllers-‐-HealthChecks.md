# Overview

The `HealthChecksController` provides a set of HTTP endpoints designed to report the health status of the API application and its critical dependencies. These endpoints are typically used by monitoring services, container orchestrators (like Kubernetes), or load balancers to determine if the application instance is running correctly and ready to serve traffic.

It relies on the following injected services:

* `ILogger<HealthChecksController>`: For logging endpoint access and any errors during checks.
* `IHealthChecksManager`: Provides business logic specifically for checking the status of external dependencies like the database.
* `ICacheManager`: Provides access to caching mechanisms (both in-memory and distributed like Redis) to check their status.

## Endpoints

### 1. Basic Application Check

* **Route:** `GET /healthchecks`
* **Purpose:** Provides a very basic check to confirm that the API application is running and responding to requests.
* **Logic:**
    1.  Logs that the endpoint was reached.
    2.  Immediately returns `200 OK`. If the application can respond, it's considered minimally healthy at this level.
    3.  Catches general exceptions and returns `500 Internal Server Error`.
* **Response Codes:** 200, 500.

### 2. Database Connection Check

* **Route:** `GET /healthchecks/db`
* **Purpose:** Specifically checks the application's ability to connect to its primary database.
* **Logic:**
    1.  Calls the `_healthChecksManager.CheckDbConnection` method. This method encapsulates the logic to attempt a connection or simple query against the database.
    2.  If the `CheckDbConnection` method completes without throwing an exception, it indicates success, and the controller returns `200 OK`.
    3.  If `CheckDbConnection` throws an exception (e.g., cannot connect), the exception is caught, logged, and the controller returns `500 Internal Server Error`.
* **Response Codes:** 200, 500.

### 3. In-Memory Cache Check

* **Route:** `GET /healthchecks/memory-cache`
* **Purpose:** Checks the functionality of the application's in-memory caching mechanism.
* **Parameters:** Accepts an optional query parameter `external` (boolean), though it is not currently used in the logic.
* **Logic:**
    1.  Defines a test cache key (`"cachedItem"`) and specifies `CacheType.InMemory`.
    2.  Attempts to retrieve the item from the in-memory cache using `_cacheManager.GetFromCache`.
    3.  **If the item is not found (cache miss):**
        * Saves the current `DateTime.UtcNow` to the cache under the test key with a long expiry (e.g., 1 month) using `_cacheManager.SaveInCache`.
        * Immediately attempts to retrieve the item again.
    4.  Returns the retrieved `DateTime` value (either the initially found value or the one just written) with a `200 OK` status.
    5.  If any cache operation fails and throws an exception, it's caught, logged, and the controller returns `500 Internal Server Error`.
* **Response Codes:** 200, 500.

### 4. Redis Cache Check

* **Route:** `GET /healthchecks/redis-cache`
* **Purpose:** Checks the functionality and connectivity of the configured Redis distributed cache.
* **Parameters:** Accepts an optional query parameter `external` (boolean), though it is not currently used in the logic.
* **Logic:**
    1.  Defines a test cache key (`"cachedItem"`) and specifies `CacheType.Redis`.
    2.  Attempts to retrieve the item from the Redis cache using `_cacheManager.GetFromCache`.
    3.  **If the item is not found (cache miss):**
        * Saves the current `DateTime.UtcNow` to Redis under the test key with a long expiry using `_cacheManager.SaveInCache`.
        * Immediately attempts to retrieve the item again from Redis.
    4.  Returns the retrieved `DateTime` value with a `200 OK` status.
    5.  If any Redis operation fails (e.g., connection issue) and throws an exception, it's caught, logged, and the controller returns `500 Internal Server Error`.
* **Response Codes:** 200, 500.
# Overview

The `LogsManager` class, located in the `ModularNet.Business.Implementations` namespace, is responsible for managing the process of writing application log entries (`ModularNetLog`) to persistent storage. It implements the `ILogsManager` interface.

A key feature of this manager is its implementation of a **time-based log de-duplication strategy** using an in-memory cache. This prevents the log storage from being flooded with identical messages repeated in quick succession.

# Dependencies

This manager relies on the following injected services:

* `ILogsRepository`: An interface (implemented in Infrastructure) that provides the actual data access logic for writing `ModularNetLog` objects to the database or other persistent log storage.
* `ICacheManager`: Used to access the caching system (specifically the In-Memory cache in this implementation) for the de-duplication mechanism.

# Core Logic: `WriteLogToDb()` Method

The manager provides one primary method for writing logs:

* **`async Task WriteLogToDb(ModularNetLog modularNetLog)`**:
    * **Purpose:** Persists a given `ModularNetLog` entry, but only if a log entry with the exact same message content has not already been logged within the last 5 minutes.
    * **De-duplication Mechanism:**
        1.  **Check Cache:** It uses the `LogMessage` property of the incoming `modularNetLog` object as a key to query the In-Memory cache (`_cacheManager.GetFromCache<string>(modularNetLog.LogMessage, CacheType.InMemory)`).
        2.  **If Cache Miss (Log Message Not Seen Recently):**
            * If the cache key (the log message) is not found (`cachedLog == null`), it means this specific message hasn't been logged in the last 5 minutes.
            * The manager then **adds a marker** to the In-Memory cache using the `LogMessage` as the key. An empty string is used as the value, and the cache entry is set to expire after 300 seconds (5 minutes). This marks the message as "recently seen".
            * Subsequently, it calls `_logsRepository.WriteLogToDb(modularNetLog)` to **persist the actual log entry** to the database.
        3.  **If Cache Hit (Log Message Seen Recently):**
            * If the cache key *is* found (`cachedLog != null`), it indicates that an identical log message was processed within the last 5 minutes.
            * In this case, the manager **does nothing further**, effectively suppressing the duplicate log entry from being written to the database again.

# Rationale

The de-duplication logic implemented here serves to:

* **Reduce Log Noise:** Prevents identical error messages or events that occur repeatedly in a short period from overwhelming the log storage.
* **Save Storage Space:** Conserves database/log storage by only storing the first occurrence of a specific message within the defined time window (5 minutes).
* **Improve Log Analysis:** Makes it easier to identify unique issues without wading through numerous identical entries.

# Role in ModularNet Architecture

As part of the **Business Logic layer**, `LogsManager`:

* Encapsulates the business rule concerning log de-duplication.
* Coordinates between caching (`ICacheManager`) and data persistence (`ILogsRepository`).
* Provides a single point of control (`ILogsManager` interface) for writing logs in a managed way, abstracting the de-duplication logic from the components that generate log events (like the `LogsController`).
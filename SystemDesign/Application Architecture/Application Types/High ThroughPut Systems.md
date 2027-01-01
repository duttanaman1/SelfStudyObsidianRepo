ByteStream (`MultipartFile` or `InputStream`) to send data from UI to backend
Backend to backend use gRPC: Low payload size, faster Serialization, strong contracts

ETL or ELT=> ELT(Extract transform Load): Stream the raw CSV into a temporary "Staging Table" or a cloud bucket (S3/GCS), then use a single SQL command to move/transform it into the final schema. Loading raw strings into a database is faster than performing object mapping and validation in the JVM

Database Batching:
Use **`JdbcTemplate`** with a batch update. JPA/Hibernate is often too slow due to its persistence context management.
Use a `TaskExecutor` to process different chunks of the CSV in parallel, provided your DB can handle the concurrent write load without row-level contention.

**SWR (Stale-While-Revalidate)** is a powerful strategy to ensure the UI feels instantaneous while keeping the underlying data fresh. At your senior level, the implementation isn't just about calling a hook; it’s about managing **cache invalidation strategies** and **render performance**.
# Optimized SWR Hook with Selectors

In a data-heavy app, you don't want your component to re-render just because a background revalidation happened if the _specific_ data you're using hasn't changed. Since SWR doesn't have native selectors like TanStack Query, we use `useMemo`.
```javascript
import useSWR, { mutate } from 'swr';
import { useMemo } from 'react';

const fetcher = (url) => fetch(url).then((res) => res.json());

export function useDashboardData(filterThreshold) {
  const { data, error, isValidating } = useSWR('/api/analytics/large-dataset', fetcher, {
    revalidateOnFocus: false, 
    dedupingInterval: 10000, // 10s deduplication for high-throughput backends
    fallbackData: [],         // Prevents 'undefined' flickers
  });

  // RENDER PERFORMANCE: Memoize the transformation to avoid O(N) 
  // calculations on every parent re-render.
  const processedData = useMemo(() => {
    if (!data) return [];
    return data.filter(item => item.value > filterThreshold);
  }, [data, filterThreshold]);

  return {
    data: processedData,
    isLoading: !error && !data,
    isSyncing: isValidating
  };
}
```

## 2. Manual Cache Invalidation & Optimistic UI

When you upload that CSV we discussed earlier, you shouldn't wait for the ETL to finish to update the UI. You "prime" the cache.
```javascript
const handleCsvUpload = async (file) => {
  const optimisticData = [...currentData, { id: 'temp', status: 'processing' }];
  
  // 1. Optimistic Update: Update local cache immediately without a fetch
  // Second arg 'false' prevents SWR from revalidating immediately
  mutate('/api/analytics/large-dataset', optimisticData, false);

  try {
    await uploadService(file); // Your Spring Boot Backend call
    
    // 2. Global Invalidation: Trigger a fresh fetch to sync with DB
    mutate('/api/analytics/large-dataset'); 
  } catch (err) {
    // 3. Rollback on failure
    mutate('/api/analytics/large-dataset'); 
  }
};
```

To handle a data-heavy dashboard as a senior developer, your focus should be on **memory efficiency** and **minimizing main-thread blocking**.

Here is a high-performance implementation pattern using SWR that handles a large dataset, prevents unnecessary re-renders, and manages cache lifecycle.

## Render Performance: The "Windowing" Connection

For a dashboard displaying thousands of rows from a CSV, SWR only solves the _data_ side. The _DOM_ side requires **Virtualization**.

> **Senior Tip:** Even with SWR’s fast caching, if you map 5,000 items into the DOM, the browser will lag. Combine SWR with `react-window` or `virtuoso`. The `data` array from SWR should be passed directly into the virtual list’s `itemData` prop.

___

As a senior developer, you know the `@Transactional` and `@Async` intersection is where most Spring "proxy-magic" bugs happen. The key is remembering that **Transactions are bound to a single ThreadLocal**. When you start an `@Async` task, you lose the parent transaction context.

## 1. One Transaction, Multiple Async (Fast Fail)

In this pattern, you want a "Coordinator" transaction. If one async task fails, you need to signal the others to stop or roll back the coordinator.

**The Catch:** You cannot truly "roll back" an async thread from another thread once it has committed. To achieve "Fast Fail," you use **`CompletableFuture.allOf()`**.

### Implementation Strategy:

1. **Coordinator:** Start a transaction.
2. **Dispatch:** Call multiple `@Async` methods that return `CompletableFuture`.
3. **Wait & Join:** Use `allOf(...).join()`. If any thread throws an exception, the coordinator catches it and rolls back its own state.

```java
@Service
public class BatchUploadCoordinator {

    @Transactional
    public void processUpload(List<Data> items) {
        // Start async tasks
        CompletableFuture<Void> task1 = asyncService.processPart(items.subList(0, 100));
        CompletableFuture<Void> task2 = asyncService.processPart(items.subList(100, 200));

        try {
            // Fast Fail: join() throws CompletionException if any task fails
            CompletableFuture.allOf(task1, task2).join(); 
        } catch (Exception e) {
            // This triggers rollback of the COORDINATOR transaction
            throw new RuntimeException("Sub-task failed, aborting upload", e);
        }
    }
}
```

_Note: The `@Async` methods must have their own `@Transactional(propagation = Propagation.REQUIRES_NEW)` if they perform DB writes, as they cannot join the coordinator's transaction._

## 2. Parent Async, Independent Transactions

This is the standard **"Fire and Forget"** or **"Worker"** pattern. The UI sends the CSV, the controller returns `202 Accepted`, and a background thread iterates through chunks, each saving independently.

### Implementation Strategy:

1. **Parent `@Async`:** Orchestrates the loop.
2. **Child `@Transactional`:** Each chunk is a separate atomic unit.

```java
@Service
public class CsvOrchestrator {

    @Async
    public void runHeavyEtl(List<Data> allData) {
        // This runs in a background thread
        List<List<Data>> chunks = partition(allData, 500);
        
        for (List<Data> chunk : chunks) {
            try {
                // Each call creates a NEW independent transaction
                dbService.saveChunk(chunk);
            } catch (Exception e) {
                log.error("Chunk failed, but moving to next one", e);
                // The parent loop continues!
            }
        }
    }
}

@Service
public class DbService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveChunk(List<Data> chunk) {
        jdbcTemplate.batchUpdate(...);
    }
}
```

---

## Senior Level Gotchas

|**Feature**|**Behavior**|
|---|---|
|**Self-Invocation**|Calling `@Async` or `@Transactional` from within the same class fails (proxy bypass). Use a separate `@Service`.|
|**Thread Pool**|For high throughput, define a custom `TaskExecutor` with a `BoundedQueue`. Default `SimpleAsyncTaskExecutor` creates new threads without limit ($O(N)$ memory risk).|
|**Exerting Backpressure**|If the CSV has 1M rows, don't create 1M `CompletableFutures`. Use a `BlockingQueue` or a fixed-size `Semaphore` to limit concurrent async tasks.|

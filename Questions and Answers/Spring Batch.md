# 1. What is Spring Batch and when should you use it?

Spring Batch is a framework for large-scale batch processing—handling high-volume, repeatable, and reliable data jobs.

Typical use cases:

- ETL pipelines
- Report generation
- Data migration

Senior insight:
Use batch when processing large datasets offline or asynchronously; not for real-time request processing.

# 2. What are the core components: Job, Step, Chunk, Tasklet?

Job:

- Entire batch process

Step:

- A phase in job (e.g., read → process → write)

Chunk:

- Unit of work in chunk-oriented processing

Tasklet:

- Single operation step (non-chunk)

stepBuilderFactory.get("step")
    .<Input, Output>chunk(100)

Senior insight:
Chunk model is for scalable processing; Tasklet is for simple one-off tasks.

# 3. How does chunk-oriented processing work?

Flow:

1. Read N items
2. Process them
3. Write them as a batch
4. Commit transaction

.chunk(100)

Benefits:

- Reduced DB calls
- Better throughput

Senior insight:
Chunk size directly impacts performance and memory usage.

# 4. What is the role of ItemReader, ItemProcessor, and ItemWriter?

ItemReader:

- Reads data from source

ItemProcessor:

- Transforms data

ItemWriter:

- Writes processed data

ItemReader -> ItemProcessor -> ItemWriter

Senior insight:
Keep these components stateless and idempotent.

# 5. What are common ItemReader implementations?

- JdbcCursorItemReader
- FlatFileItemReader
- JpaPagingItemReader

Senior insight:
Choose based on data source and volume (cursor vs paging matters).

# 6. What does ItemProcessor typically do?

- Data transformation
- Validation
- Filtering (return null to skip)

return item.isValid() ? item : null;

Senior insight:
Processor should not have side effects; keep it pure.

# 7. How does ItemWriter work?

Writes chunk of processed items in batch.

public void write(List<? extends Item> items) {}

Senior insight:
Batch writes improve performance (e.g., JDBC batch insert).

# 8. What is restartability in Spring Batch?

Spring Batch stores job metadata in DB (JobRepository).

On failure:

- Job restarts from last successful step/chunk

Senior insight:
Critical for long-running jobs—avoid reprocessing everything.

# 9. How does Spring Batch track job progress?

Uses metadata tables:

- JobInstance
- JobExecution
- StepExecution

Stores:

- Status
- Read/write counts

Senior insight:
Metadata enables monitoring + restart capability.

# 10. What is skip logic in Spring Batch?

Allows skipping faulty records without failing job.

.skip(Exception.class)
.skipLimit(10)

Senior insight:
Useful for dirty data; but excessive skips may hide data issues.

# 11. What is retry logic?

Retries failed operations before failing.

.retry(Exception.class)
.retryLimit(3)

Senior insight:
Retry for transient failures (DB/network), not for bad data.

# 12. What is the difference between skip and retry?

Skip:

- Ignore bad record and continue

Retry:

- Re-attempt processing same record

Senior insight:
Retry handles temporary failures; skip handles permanent data issues.

# 13. What is a Tasklet and when should you use it?

Tasklet executes single task (no chunking).

tasklet((contribution, chunkContext) -> {
    // logic
    return RepeatStatus.FINISHED;
});

Use cases:

- File cleanup
- Triggering external job

Senior insight:
Use Tasklet for procedural steps, not data pipelines.

# 14. What is partitioning in Spring Batch?

Splits a step into multiple parallel executions.

Each partition processes subset of data.

partitioner.partition(4);

Senior insight:
Partitioning improves throughput for large datasets.

# 15. How does partitioned step execution work?

Flow:

1. Master step divides work
2. Worker steps execute in parallel
3. Results aggregated

Senior insight:
Requires thread-safe readers/writers or isolated data partitions.

# 16. What is the difference between partitioning and parallel steps?

Partitioning:

- Same step split across data partitions

Parallel steps:

- Different steps run concurrently

Senior insight:
Partitioning = data parallelism, Parallel steps = workflow parallelism.

# 17. What are challenges with parallel processing in batch?

- Data consistency
- Thread safety
- Transaction boundaries

Senior insight:
Parallelism increases complexity; correctness comes first.

# 18. How do you ensure idempotency in batch jobs?

Ensure re-running job doesn’t duplicate data.

Strategies:

- Use unique constraints
- Track processed records

Senior insight:
Idempotency is essential for restartable jobs.

# 19. What are common performance tuning knobs in Spring Batch?

- Chunk size
- Fetch size
- Commit interval
- Parallelism

Senior insight:
Tune based on I/O vs CPU bottlenecks.

# 20. What are best practices for designing batch jobs?

- Keep steps independent
- Use chunk processing for large data
- Enable restartability
- Monitor job execution
- Handle failures explicitly

Senior insight:
Batch systems fail in production due to edge cases—design for failure, not just success.

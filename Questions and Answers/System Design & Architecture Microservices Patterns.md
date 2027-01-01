
# 1. What is the SAGA pattern in microservices?

SAGA manages distributed transactions using a sequence of local transactions with compensating actions on failure.

Flow:

- Each service performs its transaction
- Publishes event → next service continues
- On failure → compensating transactions triggered

Senior insight:
SAGA replaces 2PC with eventual consistency + explicit failure handling.

# 2. What is the difference between choreography and orchestration in SAGA?

Choreography:

- Services react to events
- No central coordinator

Orchestration:

- Central orchestrator controls flow

Choreography: Service A → event → Service B → event → Service C
Orchestration: Orchestrator → A → B → C

Senior insight:
Choreography = loose coupling but harder to debug; Orchestration = control but central dependency.

# 3. When should you use choreography vs orchestration?

Choreography:

- Simple flows
- Few services

Orchestration:

- Complex workflows
- Need visibility/control

Senior insight:
As system grows, orchestration becomes easier to manage.

# 4. What is the Outbox pattern?

Ensures reliable event publishing with DB consistency.

Flow:

1. Write business data + event to same DB transaction
2. Separate process publishes event to broker

INSERT INTO orders ...
INSERT INTO outbox_events ...

Senior insight:
Avoids dual-write problem (DB + Kafka inconsistency).

# 5. How does Outbox solve the dual-write problem?

Without Outbox:

- DB write succeeds, event publish fails → inconsistency

With Outbox:

- Single DB transaction ensures atomicity
- Async publisher reads and publishes

Senior insight:
Outbox guarantees “at-least-once” event delivery.

# 6. What are challenges with Outbox pattern?

- Duplicate events
- Cleanup of outbox table
- Event ordering

Senior insight:
Consumers must be idempotent.

# 7. What is CQRS?

Command Query Responsibility Segregation separates:

- Writes (commands)
- Reads (queries)

// Command
createOrder()

// Query
getOrder()

Senior insight:
Allows independent scaling and optimization of read/write paths.

# 8. When should you use CQRS?

- Read-heavy systems
- Complex queries
- Different data models for read vs write

Senior insight:
Adds complexity—use only when scaling demands it.

# 9. What is Event Sourcing?

Stores state as sequence of events instead of current state.

Example:

- Instead of balance = 100
- Store: +50, +30, +20

Senior insight:
State can be reconstructed at any time.

# 10. What are benefits of Event Sourcing?

- Audit trail
- Replay capability
- Temporal queries

Senior insight:
Powerful but complex to implement and maintain.

# 11. What are drawbacks of Event Sourcing?

- Complex debugging
- Event versioning issues
- Storage growth

Senior insight:
Requires strong discipline in event design.

# 12. What is Sidecar pattern?

Helper service deployed alongside main service.

Examples:

- Logging
- Monitoring
- Proxy

Senior insight:
Sidecar offloads cross-cutting concerns from main service.

# 13. What is Ambassador pattern?

Proxy acting as client-side gateway.

Responsibilities:

- Routing
- Retries
- Circuit breaking

Senior insight:
Simplifies service communication logic.

# 14. What is Anti-Corruption Layer (ACL)?

Layer that translates between different models/systems.

Use case:

- Integrating legacy systems

Senior insight:
Prevents external system design from polluting internal domain.

# 15. What is Strangler Fig pattern?

Gradually replaces legacy system with new system.

Flow:

- Route some traffic to new service
- Slowly expand

Senior insight:
Safer migration strategy than big-bang rewrite.

# 16. What is Bulkhead pattern?

Isolates system components to prevent cascading failures.

Example:

- Separate thread pools for different services

Senior insight:
Failure in one part should not take down entire system.

# 17. What is Retry pattern?

Retries failed operations.

retry(3)

Used for:

- Transient failures

Senior insight:
Must be combined with backoff to avoid overload.

# 18. What is Timeout pattern?

Limits how long a request waits.

timeout = 2s

Senior insight:
Prevents resource exhaustion from slow dependencies.

# 19. How do Retry and Timeout work together?

Flow:

- Call with timeout
- On failure → retry

Senior insight:
Without timeout, retries can hang indefinitely.

# 20. What are common pitfalls in microservices patterns?

- Overusing SAGA unnecessarily
- Ignoring idempotency
- Tight coupling via events
- No observability

Senior insight:
Patterns solve problems—but overusing them creates new ones.

# 21. What are best practices for microservices architecture?

- Prefer simplicity first
- Use async communication where needed
- Design for failure
- Ensure observability
- Keep services loosely coupled

Senior insight:
Architecture success depends more on trade-offs than patterns themselves.

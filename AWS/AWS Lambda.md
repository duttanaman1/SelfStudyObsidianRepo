**AWS Lambda** — serverless compute where you run code without managing servers; executes on events and auto-scales per request

**What it is**
- Event-driven function execution → triggered by S3 upload, API call, queue message
- Fully managed → no infra provisioning, OS patching handled by AWS
- Pay per use → billed per request + execution time (ms granularity)
- Stateless → each invocation independent, no guaranteed memory of previous run

**Execution model**
- Request → routed to execution environment
- Runtime loads code → handler executes
- Environment reused (warm) or created (cold start)

```java
public class Handler implements RequestHandler<Input, Output> {
    public Output handleRequest(Input input, Context context) {
        return process(input);
    }
}
```

**Major issues**

Cold start latency — delay when new container is created
- Happens on first request or scale-up
- Higher for Java, .NET (heavy runtime init)

[[Concurrency]] limits — max parallel executions capped
- Default account-level limit → throttling if exceeded

Statelessness — no shared memory across invocations
- Cannot rely on in-memory cache/session

Timeout limits — max execution time (up to 15 mins)
- Long-running jobs fail

Dependency size / deployment package — large JARs slow startup
- Impacts cold start

VPC networking overhead — attaching Lambda to VPC adds latency
- ENI creation time slows cold start

[[Observability]] gaps — debugging distributed async flows is harder
- Logs/traces fragmented

**How issues are resolved**

Cold start mitigation
- Provisioned Concurrency → pre-warmed instances
- Use lighter runtimes (Node.js, Python over Java when possible)
- Reduce package size → remove unused deps
- Use GraalVM native image (Java)

Concurrency control
- Reserved concurrency → isolate critical functions
- Throttling + queue (SQS/[[Questions and Answers/Kafka|Kafka]]) → smooth traffic spikes

State management
- Externalize state → Amazon DynamoDB / Amazon ElastiCache
- Use /tmp for small ephemeral storage (not reliable across invocations)

Timeout handling
- Break into smaller functions → event chaining
- Use Step orchestration → [[AWS]] Step Functions

Deployment optimization
- Use Lambda Layers → share common dependencies
- Keep artifact small → faster init

VPC latency fix
- Use VPC only if needed
- Enable ENI reuse improvements (AWS managed)

Observability
- Logs → Amazon CloudWatch
- Tracing → AWS X-Ray

**When to use**

- Event-driven systems (S3, streams, queues)
- Spiky workloads → unpredictable traffic
- Lightweight APIs / backend jobs

**When NOT to use**
- Long-running compute (>15 min)
- Ultra-low latency systems (cold start sensitive)
- Heavy stateful workloads

**Interview angle**
- Lambda = scale-to-zero compute abstraction
- Trade-off → simplicity vs control (cold start, limits)
- Always combine with queues + DLQ for reliability
- Design pattern → [[API Gateway]] → Lambda → DB / Queue → async processing

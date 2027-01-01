# 1. What is the difference between Amazon EC2, Amazon ECS, and Amazon EKS?

| EC2: | - Raw virtual machines<br>- Full control over OS and runtime       |
| ---- | ------------------------------------------------------------------ |
| ECS  | - AWS-managed container orchestration<br>- Simpler than Kubernetes |
| EKS  | - Managed Kubernetes<br>- Full K8s ecosystem support               |

Senior insight:
EC2 → flexibility, ECS → simplicity, EKS → portability + ecosystem. Choose based on operational complexity tolerance.
# 2. When should you use EC2 vs ECS vs EKS?

| EC2: | - Legacy apps<br>- Custom environments              |
| ---- | --------------------------------------------------- |
| ECS  | - Microservices without Kubernetes overhead         |
| EKS  | - Multi-cloud strategy<br>- Kubernetes-native teams |
Senior insight:
Avoid EKS unless you truly need Kubernetes—operational cost is high.

# 3. What are Amazon S3 storage classes?

- Standard → frequent access
- Standard-IA → infrequent access
- One Zone-IA → cheaper, single AZ
- Glacier → archival
- Glacier Deep Archive → long-term backup

Senior insight:
Storage class selection directly impacts cost optimization.

# 4. What are S3 lifecycle policies?
Automate object transitions and deletions.
```json
{
  "Transition": {"Days": 30, "StorageClass": "GLACIER"}
}
```
Senior insight:
Lifecycle policies are essential for managing cost at scale.

# 5. What is the difference between Amazon SQS, Amazon SNS, and Amazon EventBridge?

| SQS         | - Queue (point-to-point)<br>- Pull-based                     |
| ----------- | ------------------------------------------------------------ |
| SNS         | - Pub/Sub (fan-out)<br>- Push-based                          |
| EventBridge | - Event routing with rules<br>- Integrates with AWS services |
Senior insight:
SQS = buffering, SNS = broadcasting, EventBridge = event-driven integration.

# 6. When should you use SQS vs SNS vs EventBridge?

| SQS         | - Decoupling services<br>- Backpressure handling       |
| ----------- | ------------------------------------------------------ |
| SNS         | - Notify multiple subscribers                          |
| EventBridge | - Event-driven architecture<br>- Complex routing rules |

Senior insight:
Often used together (SNS → SQS [[Fan-Out Pattern|fan-out pattern]]).

# 7. What is Amazon RDS Multi-AZ?
Provides high availability.
- Synchronous replication to standby
- Automatic failover

Senior insight:
Multi-AZ improves availability, not read scalability.

# 8. What is RDS Read Replica?
- Asynchronous replication
- Used for scaling reads

Senior insight:
Read replicas introduce replication lag.

# 9. Multi-AZ vs Read Replica — key difference?
Multi-AZ:
- HA (failover)

Read Replica:
- Scaling reads

Senior insight:
Use both together for HA + scalability.

# 10. What is [[AWS Lambda]] and when should you use it?
Serverless compute:
- No server management
- Event-driven execution

Use cases:
- APIs
- Event processing

Senior insight:
Great for burst workloads, not long-running processes.

# 11. What is cold start in Lambda?
Delay when function initializes.
Causes:

- Container startup
- Dependency loading

Senior insight:
Critical for latency-sensitive APIs.

# 12. How do you reduce Lambda cold start?

- Keep functions warm
- Reduce package size
- Use provisioned concurrency

Senior insight:
Provisioned concurrency trades cost for predictable latency.

# 13. What are Lambda concurrency limits?

- Default regional limit
- Concurrent executions capped

Senior insight:
Exceeding limit → throttling; must design for backpressure.

# 14. What is a Amazon VPC?
Isolated network in AWS.

Components:

- Subnets
- Route tables
- Gateways

Senior insight:
VPC is foundation of network security and isolation.

# 15. What are subnets in VPC?
Subdivisions of VPC.

Types:

- Public → internet access
- Private → no direct internet

Senior insight:
Place sensitive resources in private subnets.

# 16. What are security groups?

- Instance-level firewall
- Stateful

Allow inbound 80 → auto allows response outbound

Senior insight:
Primary mechanism for controlling traffic.

# 17. What are NACLs (Network ACLs)?

- Subnet-level firewall
- Stateless

Rules:

- Explicit allow/deny

Senior insight:
Use NACLs for coarse-grained control, SGs for fine-grained.

# 18. Security Groups vs NACLs — key difference?

Security Groups:

- Stateful
- Instance-level

NACLs:

- Stateless
- Subnet-level

Senior insight:
Most control should be via security groups.

# 19. What are common AWS architecture mistakes?

- Overusing EKS
- No cost optimization in S3
- Ignoring Lambda limits
- Poor VPC design

Senior insight:
Cloud failures are often design mistakes, not service failures.

# 20. What are best practices for AWS architecture?

- Design for failure (multi-AZ)
- Use managed services
- Optimize cost with lifecycle policies
- Secure with least privilege
- Monitor everything

Senior insight:
Cloud advantage comes from managed services + elasticity, not just lifting and shifting workloads.

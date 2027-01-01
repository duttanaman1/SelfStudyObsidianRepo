[[Strangler Fig]]* Moving from legacy systems to modern/cloud architecture **Mental model:** The 6Rs — a spectrum from zero transformation to full re-architecture

# Why Migrate?

|Pain Point|Root Cause|
|---|---|
|High maintenance cost|Old tech stack, vendor EOL|
|Scalability ceiling|Monolith, on-prem infra|
|Developer productivity loss|Tech debt, outdated tooling|
|Security vulnerabilities|Unpatched legacy dependencies|
|Slow feature delivery|Tightly coupled architecture|
# The 6Rs Framework

> **Architectural view:** Each strategy trades effort ↔ value. Pick based on business criticality, time-to-market, and team capability.

## 1. 🪦 Retire
- **What:** Decommission the application entirely
- **When:** App has no users, duplicated by another system, or zero business value
- **Effort:** None | **Risk:** None
- **✅ Pro:** Reduces cost immediately
- **❌ Con:** Requires audit to confirm it's truly unused

## 2. 🔒 Retain (Revisit)
- **What:** Keep as-is, migrate later (or never)
- **When:** App is too complex/risky to move now; regulatory hold; recent investment
- **Effort:** Near-zero | **Risk:** Low
- **✅ Pro:** No disruption, no cost now
- **❌ Con:** Accrues more tech debt; deferred problem

> 💡 "Retain" is not a solution — it's a **tactical pause**. Always attach a review date.

## 3. 🚚 Rehost (Lift & Shift)
- **What:** Move app to cloud **as-is**, no code changes. Same architecture, new infra.
- **When:** Fast migration target, pressure to exit data center
- **Tools:** AWS MGN, Azure Migrate, CloudEndure
- **Effort:** Low | **Risk:** Low | **Speed:** Fast
- **✅ Pros:**
    - Fastest path to cloud
    - No code changes = no regression risk
    - Good for bulk migrations (hundreds of VMs)
- **❌ Cons:**
    - No [[cloud-native]] benefits (no auto-scaling, no managed services)
    - Carrying legacy problems to cloud
    - Often costs more on cloud vs on-prem (VMs are expensive)

> **Architectural insight:** Rehost is a **staging strategy**, not a destination. Plan a follow-up modernization pass.

## 4. 🔧 Replatform (Lift, Tinker & Shift)
- **What:** Move with **targeted optimizations** — no core architecture change
- **Examples:**
    - Move DB from on-prem Oracle → AWS RDS (managed)
    - Move app server → Elastic Beanstalk / App Service
    - Swap self-managed JVM → containerized JVM on ECS
- **Effort:** Medium | **Risk:** Medium
- **✅ Pros:**
    - Gets some cloud benefits (managed patching, backups, HA)
    - Moderate effort, meaningful improvement
- **❌ Cons:**
    - Temptation to over-optimize = scope creep
    - Still carries monolith's coupling problems

> **Rule of thumb:** Change the **platform**, not the **code logic**.

## 5. 🧬 Refactor / Re-architect
- **What:** Fundamentally redesign the app to be cloud-native
- **Examples:**
    - Monolith → [[Microservices]]
    - Batch jobs → Event-driven (Kafka, SQS)
    - Stateful app → Stateless + external state (Redis, DB)
    - REST polling → Event streaming
- **Effort:** High | **Risk:** High | **Value:** Maximum
- **✅ Pros:**
    - Full cloud-native benefits: elasticity, resilience, CI/CD
    - Enables independent team scaling (Conway's Law alignment)
    - Best long-term TCO
- **❌ Cons:**
    - Expensive and slow (months to years)
    - High coordination overhead
    - Risk of "big bang" failure if not incremental

> **Architectural insight:** Use the **[[Strangler Fig Pattern]]** — don't rewrite in one go. Route traffic gradually from old → new paths. Old system strangles to death over time.

### Strangler Fig Flow

```
Legacy App
    │
    ├─── Route A ──► New Microservice (new feature)
    ├─── Route B ──► New Microservice (migrated)
    └─── Route C ──► Legacy (not yet migrated)
```


## 6. 🛒 Repurchase (Drop & Shop)

- **What:** Replace custom app with a **SaaS product**
- **Examples:**
    - Custom CRM → Salesforce
    - In-house HR system → Workday
    - Custom email server → Google Workspace / M365
- **Effort:** Medium (data migration + change mgmt) | **Risk:** Medium
- **✅ Pros:**
    - Immediate access to modern features
    - No maintenance burden
    - Fast value delivery
- **❌ Cons:**
    - Vendor lock-in (switching cost later)
    - Loss of customization
    - Data migration complexity
    - License cost can exceed build cost at scale

# Decision Framework

```
Is the app still needed?
 └─ No → RETIRE
 └─ Yes ↓
     Is there a SaaS that replaces it?
      └─ Yes + vendor risk acceptable → REPURCHASE
      └─ No ↓
          Is migration urgent / low risk tolerance?
           └─ Yes → REHOST (then revisit)
           └─ No ↓
               Is core architecture still valid?
                └─ Yes (just needs managed infra) → REPLATFORM
                └─ No (tightly coupled, can't scale) → REFACTOR
                └─ Not sure yet → RETAIN (with review date)
```

---

# Migration Patterns (used during Refactor)

|Pattern|Use Case|
|---|---|
|**Strangler Fig**|Incrementally replace legacy; zero big-bang risk|
|**Anti-Corruption Layer (ACL)**|Translate between legacy and new domain models|
|**Branch by Abstraction**|Refactor internals without changing external API|
|**Parallel Run**|Run old + new simultaneously, compare output|
|**Feature Flags**|Route % of traffic to new implementation|

# Common Pitfalls

- **Lift & shift as a final state** → paying cloud prices for on-prem architecture
- **Big bang refactor** → never ships; always "almost done"
- **No [[Strangler Fig|strangler fig]]** → trying to replace everything at once
- **Ignoring data migration** → schema incompatibilities discovered late
- **Skipping rollback planning** → no way to recover when new system fails
- **Underestimating change management** → devs/ops don't know the new platform

# Java-Specific Notes

- **Spring Boot apps:** Easy to containerize → good Replatform candidate (→ ECS/K8s)
- **EJB/Monolith apps:** Refactor to Spring Boot [[Microservices|microservices]] using Strangler Fig
- **Legacy JDBC → JPA/Hibernate:** Common replatform step; watch N+1 query regressions
- **JAX-RS/SOAP APIs:** Consider ACL to expose new REST/[[gRPC]] facade while legacy runs underneath

# Related Topics

- [[Strangler Fig Pattern]]
- [[Microservices vs Monolith]]
- [[Cloud Native Architecture]]
- [[Event-Driven Architecture]]
- [[Conway's Law]]
- [[Domain Driven Design]]

# Tell me about a time when you strongly disagreed with your manager or peer on something you considered very important to the business.
In my experience, most business requirements go through multiple rounds of review before reaching the development phase, so strong disagreements are rare. However, there was one instance where I found myself in a significant technical debate with our Solution Architect.

We were implementing a **key rotation system**, and I proposed exposing key operational metrics directly through our health endpoint — specifically details like which role (worker or sweeper) a given instance was running, the number of buckets processed, the rate of bucket processing, the last recorded heartbeat of the key rotation process, and how long each role had been running. My reasoning was business-driven: **BizOps needed real-time visibility** into how key rotation was progressing, and surfacing this on the health endpoint would eliminate the need to grant them direct database access — reducing security risk and operational overhead.

The Solution Architect disagreed, arguing that health endpoints should strictly reflect system liveness and not expose live operational metrics, and that no one would realistically use the health endpoint to monitor ongoing key rotation.

Rather than simply accepting the decision, **I continued to advocate for the underlying business need** — ensuring BizOps had a lightweight, secure way to monitor key rotation without database access. I reframed the conversation away from _where_ the metrics should live and toward _what problem we were solving_. This shift in perspective led us to a **collaborative compromise**: we designed and built a dedicated observability API that exposed exactly those metrics in a structured, purpose-built way.

The outcome was actually better than my original proposal — a cleaner architecture with a clear separation of concerns, while still fully addressing the operational visibility needs of the business.

# Tell me about a time when you overcommitted yourself or your company to meet high customer expectations.
During our Angular-to-React migration in a microfrontend architecture, a teammate completed a critical feature in Angular but late in the cycle we realized the target module had already migrated to React. The issue was further complicated because he was about to go on leave, and only two developers, including me, had strong React experience.

Since the release was customer-facing and time-sensitive, I voluntarily took ownership of rebuilding the feature in React despite already being near sprint capacity. I migrated the functionality into the React microfrontend, ensured integration compatibility, and added proper testing to avoid regressions.

To meet the deadline, I had to work overnight and during the weekend, but we successfully delivered the release on time without impacting the migration roadmap. Afterward, I also pushed for React knowledge-sharing sessions to reduce dependency on a small set of engineers for future migrations.
# Give me an example of a complex problem you solved with a simple solution.
One complex problem I worked on involved our distributed key refresh mechanism for encryption.
Because the system was distributed, different node instances could temporarily use different encryption keys, creating inconsistency.

The initial design tried to solve this using Cassandra LWT operations, rollback handling, aggressive cache invalidation, and race-condition management to keep JVM caches synchronized. While it worked, the solution became operationally heavy and difficult to reason about.

I proposed a much simpler design. Instead of forcing synchronization across nodes, I redesigned the local key cache as a `NavigableMap<Instant, Key>`, where each key was associated with its activation timestamp. New keys were preloaded into all instances before activation, and each node automatically switched keys once `currentTime > activationTime`.

To handle minor clock differences between servers, I also introduced clock-skew padding so instances transitioned safely within a controlled window.

This removed the need for forced cache invalidations, rollback coordination, and most race-condition handling logic, making the system both simpler and more reliable while improving maintainability and operational stability.
# Give me an example of a mission or goal you didn't think was achievable.
One goal that initially felt very difficult was reducing the disaster recovery recovery-point objective for our Cassandra-based platform handling sensitive data.

Our DBA-supported recovery process had an RPO of nearly 2 hours. Even with incremental backups from SSTable logs, the system could still lose close to 2 hours of data during a major failure, which was a significant business risk for our use case.

What made it harder was that we were the first internal team using Cassandra as a primary permanent datastore, so there wasn’t an existing internal pattern to follow. I started researching how other large-scale distributed systems solved similar problems. I looked into Netflix’s CDC-based approach where changes were streamed into another datastore for recovery purposes.

I then explored Cassandra CDC integration with Kafka, but the Cassandra version we were using didn’t support the approach in a stable and compatible way.

Instead of stopping there, I proposed a simpler custom recovery design using a WAL-inspired append-only logging mechanism. Before or alongside database writes, critical operations were persisted into durable NAS/SAN-backed logs, which could later be replayed for recovery. We also evaluated write-ahead vs write-behind tradeoffs based on consistency and latency requirements.

The solution reduced the estimated recovery point from around 2 hours to nearly 2 minutes, and it gave the platform a much stronger disaster recovery posture without requiring a risky Cassandra upgrade or major infrastructure redesign.

# Tell me about something you've worked on to improve your overall work effectiveness.
One thing I’ve consciously worked on is improving how I manage engineering productivity and execution consistency, especially while handling multiple parallel responsibilities.

I started building a more structured workflow for myself. I begin the day by reviewing production alerts, emails, team messages, and current sprint progress to identify the highest-priority work instead of reacting randomly throughout the day. I also adopted time-blocking to protect deep-focus coding hours and reduce context switching caused by meetings and ad-hoc interruptions.

On the collaboration side, I improved my technical documentation practices by writing clearer design notes, implementation details, and operational runbooks. This significantly reduced repetitive questions from teammates and helped accelerate onboarding and feature handovers.

I also became more data-driven with estimations by tracking estimated vs actual delivery time and retrospecting on misses. Over time, this improved my sprint planning accuracy and helped me identify recurring bottlenecks earlier.

Additionally, I created a personal engineering knowledge base to document production learnings, debugging patterns, and architectural decisions so I wouldn’t repeatedly solve the same problems from scratch.

Finally, I made my PR reviews more systematic by using a checklist-based approach covering scalability, concurrency, security, observability, and test coverage. That helped me provide faster and higher-quality review feedback while reducing defects reaching later stages.

# Tell me about a time when you had to work with a difficult peer.
One challenging situation I faced was with delayed and inefficient code reviews from a senior developer and tech lead on my team.

I used to raise PRs 5–6 days before sprint closure and regularly followed up through team channels and direct messages, but reviews would often happen only on the last day of the sprint. This created delivery pressure because there wasn’t enough time left to address feedback properly. The review process itself was also inefficient — reviewers would comment on only one issue at a time instead of reviewing the PR holistically, which caused multiple review cycles and sprint spillovers.

Instead of treating it as a personal conflict, I approached it as an engineering process problem affecting delivery predictability. After initially raising it verbally without much improvement, I started tracking metrics like PR raise dates, first review dates, feedback turnaround time, and sprint spillages. I presented this data during sprint retrospectives to objectively show the impact on delivery timelines.

I also came prepared with solutions. I proposed a lightweight team agreement where PRs older than two days must either be reviewed or explicitly marked blocked by the reviewer. I additionally started breaking my changes into smaller, focused PRs, which made reviews easier and faster.

Alongside that, I had direct 1-on-1 conversations with the reviewers to understand their constraints instead of relying only on reminder messages. Since the issue was impacting sprint commitments, I also framed it as a delivery risk during discussions with the scrum master and product stakeholders.

The experience taught me the importance of solving interpersonal friction through data, process improvements, and collaborative communication rather than escalation alone.

# Tell me about a time when you used external trends to improve your own company's products or services.
One example was when Java 21 introduced Virtual Threads, which was becoming a major industry trend for improving concurrency in high-throughput backend systems.

After our Java 21 migration, I took the initiative to evaluate whether Virtual Threads could improve scalability for our distributed platform. I created a POC and ran long-duration performance tests for nearly 200 minutes under production-like workloads to compare throughput, concurrency handling, and error stability against our existing thread model.

The results were mixed but insightful. We observed a throughput improvement from roughly 3.7 to 4.2 RPS, showing better concurrency utilization. However, the error rate also increased significantly from around 1–2% to nearly 8–9%, which was unacceptable for a sensitive, high-consistency system.

Instead of pushing the trend blindly into production, I documented the findings, highlighted the tradeoffs, and recommended against adoption until the ecosystem and our dependencies matured further.

The value wasn’t just the POC itself — it helped the team make a data-driven architectural decision, avoid a risky premature optimization, and build internal understanding around emerging Java concurrency models.

# Tell me about a time when a project partner reduced their involvement and you had to take on more responsibility.
During a major V3-to-V4 platform migration, one of the engineers on the project started struggling with recurring bugs and technical blockers, which began impacting delivery momentum on a highly critical migration initiative.

Rather than letting the situation affect timelines, I stepped up and took on additional coordination and technical ownership responsibilities. I organized recurring daily 1-on-1 working sessions with team members to help debug issues, unblock technical problems, and clarify implementation approaches before development started.

I also proactively reviewed and ran portions of their code locally on my own system to reproduce issues faster and understand root causes in depth. Beyond fixing immediate bugs, I helped the team think through edge cases, dependency impacts, and migration risks upfront so they could work more confidently and independently.

At the same time, I kept communication transparent with the scrum master and project leads, assuring them that we had a mitigation plan and that delivery timelines would still be met.

The extra involvement helped stabilize the project, maintain team morale during a stressful migration phase, and ultimately ensured we delivered the migration with the expected quality and timeline commitments intact.

# Tell me about a strategic decision you had to make without clear data or benchmarks.
- Feature Name: Bulk offer submit
- Not aware of how to do this, what fields were compulsory, what were optional.
- What will happen on failures
- Developed a working functionalities, but the code was not pushed. This feature was again later introduced with proper data

# Tell me about a time when you had to communicate a change in direction that you anticipated people would have concerns with.

# Tell me about a time you were thrown into a project where you had no prior experience

# Give me an example of a time you committed to a group decision even though you disagreed.

# Tell me about a time where you disagreed with a coworker, PM, or manager because you believed their decision was wrong for the customer.

# Describe a time when you took on work outside of your comfort area.
v3-v4 migration: Lead the project, became subject matter expert

# Describe a situation where you made an important business decision without consulting your manager.
SDP Project: Introduction of Health actuactor endpoint that also states the health of down stream services

# Tell me about a time when you received negative feedback.

# Give me an example of how you helped save costs or eliminate waste within your role or organization.
SDP project: Save multiple database space where same sensitive data was stored using multiple encryption keys.
Annual records rotation when updated keys are to be used.

# Describe a time when you needed to influence a peer who had a differing opinion about a shared goal.


___
Mastercard Behavioural Q&A

# Share an example of a difficult conversation that you had to have with a colleague. How did you adapt your message to ensure it was heard?

# Tell me about a time when you openly asked for candid feedback & coaching How did you use it to improve your impact and effectiveness.

# Can you tell me about a situation where you directly & candidly shared an alternative point of view, based on your own experience/knowledge? How did you adapt your message to ensure it was heard?

# Tell me about a time when you needed to adapt quickly and adjust direction, based on new information and/or changing circumstances or feedback?

# Tell me about a time when you identified, escalated, and managed risks associated with a project. How did you build contingency plans to minimize risk and maximize business impact

# Can you share a situation when you anticipated problems or risks and proactively identified solutions? How did you gather the new information?


- What did you specifically do to contribute to the success of the project?
- Who did you partner with? How did you partner?
- If you have a project that failed, what happened, what did you learn, how has it shaped your approach today?
- Tell me a technical decision that you purposes was unpopular initially . How did you persuade others?
	- Inline Retry Mechanism instead of Spring AOP on business operations instead of method executions.
	- Documented with evidences on how retries on method executions makes it harder to manage on maxRetry counts, Retry Exceptions, and forces us to always use retries even if we do not need it.
	- Supported my Document with simple POC on how inline methods makes easier to know which business operations are being retried and which exceptions are needed to be handled and what is maxRetry Count.
- Tell a technical decision that you purposed that is not used.
	- Virtual Threads instead of Platform Threads([[TaskExecutor]])
	- Even if the RPS has increases for Virtual Threads, the error rate also increases.
	- With Mastercard's internal policy of full strong consistency instead of eventual consistency for Cassandra DB, the database would overload because of Virtual Threads and could not think of backpressure mechanism to handle this.
	- Still my POC is not completely disregarded. I will test the VirtualThread vs Platform threads in production environment on matured code.
- Describe a time where you had to push back on unrealistic deadlines.
	- Implementation of Key Refresh feature on unrealistic deadlines.
	- Divided the feature into 4 parts.
		- Core Key refresh feature with happy scenario demo. This was completed
		- Added Validations, updated refresh logic, added cache,
		- E2E testing (3 or more keys scenario, clock issue )
		- Worked on the feedbacks and some more design changes. (data structure changes)
		- functional testing
- What would you do if there arises a production incident and the deadline is tightly bounded.

# Current Projects and Responsibilities

## Sensitive Data Protection
Work Done
- Integration/Automation Testing: Create Testcases using SpringBootTest that would run the application with proper database connectivity to validate the application running. Purging the data after integration test completed
- Health Check API: DB connectivity, All keys Aliases loaded properly, Key Rotation idle/active status
- [[Rate limiting|Rate Limiting]] at JVM level (Global, Client, API)
- Redesigned DDL for tables with proper cluster partitioning.
- Log level Review across Projects
- Sonar Fixes
- Caffeine based cache.
- Modified the dataStructure to NavigableMap<Instant,> for best key refresh
- Last Update Detokenization pushed into Blocking queue
- Completable futures with custom ThreadPoolTaskExecutor
- POC on [[Virtual Threads]] with performance proofs using [[Gatling]] SCALA scripts and [[BlazeMeter|Blazemeter]]
- Key Rotation (Sweeper & Worker)
- E2E testing for Key Rotation and Key Refresh
- Disaster Recovery Mechanisms for [[Database/Cassandra]] DB
- UTC timezone issue
- Handling Race condition for Key Refresh
- Retry and Idempotency issue: Not generate multiple token for same data

# Conflict & Collaboration

## Tell me about a time you disagreed with a technical decision made by your team or manager.
Situation + Task + Action+ Responsibility.
### Situation (Context of the decision):
Adding isRevoked Column instead of Status Column in Keys Table
### Task (Stake/Responsibilities):
isRevoked Column in Keys table would signify that the key is revoked.
### Action (How raised concern + What was proposed):
I suggested on using a new Status Column with values revoked, active, deactive. We already had Testcases result from End-to-end testing of key rotation and key refresh. I utilized those scenarios and produced a expected results on every scenarios when using Status column.
### Responsibility (Outcome - did you change decision + How did you align?):
Using status column was rejected and using isRevoked column was approved because code changes is minimal. Using Status Column can have some unforseen complications as well And the key rotation and key refresh design might change in future, the use of status column can be reviewed then.
## Describe a situation where you had to deal with a difficult team member.
### Who and What was the Friction
Difficulty with a Senior Developer, who was not open and helpful in explaining the code flow on which he has worked previously.
### Why Resolution mattered
I was tasked with working on the same code flow. Since it was legacy code, with unclean code (no SOLID design principles) and no LLD designs and no documentations, I was facing difficulty in understanding the code flow (What certain piece of code does, why it was added).
### Direct Conversation, empathy, finding common ground
After failed multiple direct conversations, I reached out to Team Lead who is also familiar the code flow. She then instructed me an overview of the code flow and asked me to prepare questionnaires on what pieces of code I do not understand. I used those questionnaires to consult with Senior Developer again.
### Improved working relationship or lesson learned
I learned that instead of asking the whole big question, divide that questions into sub parts and it will be easier to follow-up and get answers.

## Led a team through a hard technical problem?
- Improved performance from 12 minutes to 5 minutes after removing multiple redundancy code and implementing async processing on top of transactions.
- Disater recovery mechanism of Cassandra Database

## Dealt with disagreement on system design?
- Disagreement on Key Revocation Strategy: I said to use status column, Lead satid to use isRevoked boolean column
- Element Count based rate limiting : Architect said not needed, client should use full capacity

## Handled production incident?
Key Refresh: Keys identified as per dataType, but later I fixed to identify keys as dataType+CryptoType

## Mentored junior developers?
Guided juniors on clean code + debugging techniques.
Introduced code review checklist and pair programming.
Focused on “why” behind design decisions.
Result: better code quality, fewer review cycles.

## Took ownership beyond your role?
Accepted: detokenize TimeStamp update asynchronously removing latency implemented using seperate thread executor and blocking Queue.
Not accepted: Virtual Threads, high error rates. Will present case again after application is more mature.

## Designed a scalable system?
Handled retries, idempotency.
Seperate Thread pool Executors
Async using Completable Futures.

## Fixed a critical bug under pressure?
Some developer wrote SQL code with primary key like last version+1 for next. This failed in production, resolved right away and redeployed using Patch.

## Describe a time you shipped a system that failed in production — what did you learn?
Just fresh graduate, I was working on an important system. I wrote a SQL query save Record that uses previous record's primary key+1. I did not know that primary key was auto increment and should not be added. Local testing passed, Lower environment testing passed, failed in production because of distributed system, multiple instances trying to save with same primary key.
Learnings:
- review code design thoroughly
- how to debug.
- what are escalations in IT industry
- Learned importance of implementing learned knowledge the hard way.
## How do you prioritize competing tasks or features?
- understand the task/feature completely and divide into sub parts.
- Analyze Sub Tasks to conclude: time to complete, is dependent on other or Isolated, prioritize, completing what can be enough for now.
- Ask someone's working time to invest on isolated sub tasks.
- Provide a pre email before deadline stating only certain functionalities are achievable for the deadline.
- If time left, I make sure whatever functionalities giving is correct because they were done in pressure.
## Describe a time you had to make a decision with incomplete information
Version Migration from V3-V4 Project in Barclays.
- Did not know to which dependencies to migrate.
- Dependency migration de prioritized and worked on other code migration things.
- Studied/Analysed possible decrepated functions for dependencies online on own and possible solution in code.
- Could not migrate unless latest version available on enterprise mvn store.
## Give an example of when you influenced a technical decision without authority
- on Keys validation; instead of fast fail, display all validations failures together advide to other dev
- rampUp load injection testing when other dev writing gatling Script for performance test

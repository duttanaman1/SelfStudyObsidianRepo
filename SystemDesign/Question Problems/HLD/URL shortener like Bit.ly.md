# Functional Requirements
1. Users should be able to submit a long URL and receive a shortened version.
    - Optionally, users should be able to specify a custom alias for their shortened URL like "[www.short.ly/my-custom-alias](http://www.short.ly/my-custom-alias")
    - Optionally, users should be able to specify an expiration date for their shortened URL.
2. Users should be able to access the original URL by using the shortened URL.
# Non-Functional Requirements
1. The system should ensure uniqueness for the short codes (each short code maps to exactly one long URL)
2. The redirection should occur with minimal delay (< 100ms)
3. The system should be reliable and available 99.99% of the time (availability > consistency)
4. The system should scale to support 1B shortened URLs and 100M DAU

**Below the line (out of scope):**
- Data consistency in real-time analytics.
- Advanced security features like spam detection and malicious URL filtering.

> An important consideration in this system is the significant imbalance between read and write operations. The read-to-write ratio is heavily skewed towards reads, as users frequently access shortened URLs, while the creation of new short URLs is comparatively rare. For instance, we might see 1000 clicks (reads) for every 1 new short URL created (write). This asymmetry will significantly impact our system design, particularly in areas such as caching strategies, database choice, and overall architecture.

# Core Entities
1. **Original URL**: The original long URL that the user wants to shorten.
2. **Short URL**: The shortened URL that the user receives and can share.
3. **User**: Represents the user who created the shortened URL.
# API
``` HTTP
// Shorten a URL
POST /urls
{
  "long_url": "https://www.example.com/some/very/long/url",
  "custom_alias": "optional_custom_alias",
  "expiration_date": "optional_expiration_date"
}
->
{
  "short_url": "http://short.ly/abc123"
}
```

```HTTP
// Redirect to Original URL
GET /{short_code}
-> HTTP 302 Redirect to the original long URL
```

# High Level Design

## 1) Users should be able to submit a long URL and receive a shortened version
![[Pasted image 20260425135201.png]]
## 2) Users should be able to access the original URL by using the shortened URL
![[Pasted image 20260425135335.png]]

# Deep Dives
## 1) How can we ensure short urls are unique?
### Hash Function
- Use Math.random() to generate unique short urls.
- Challenge:
	- To counter collision probability, we need higher entropy, which means generating longer short codes. However, longer codes negate the benefit of having a short URL.
	- Detecting and resolving collisions also adds database lookups on insertion, introducing latency and complexity.
### Unique Counter with Base64
- On Each new URL increment the counter and encode it using Base64 for less space.
- Use Distributed Redis Cluster for managing counter because it's single-threaded and supports atomic operations.
- **Challenge**:
	- In a distributed environment, maintaining a single global counter can be challenging due to synchronization issues. All instances of our Primary Server would need to agree on the counter value.
## 2) How can we ensure that redirects are fast?
### In Memory Cache like Redis or Memcached
- Read Speed reduced from ~10 milliseconds to 100 nanoseconds (0.0001 ms)
- ![[Pasted image 20260425140526.png]]
- **Challenges**
	- [[Cache Invalidation|Cache invalidation]] can be complex when delete or update but is minimal because URL-Shortener is Read Heavy.
	- The cache needs time to "warm up," meaning initial requests may still hit the database until the cache is populated.
	- Memory limitations require careful decisions about cache size, eviction policies (e.g., LRU - Least Recently Used), and which entries to store.
## 3) How can we scale to support 1B shortened urls and 100M DAU?

Size of Database = ~ 500 Bytes
- short code (~8 bytes)
- long URL (~100 bytes)
- creationTime (~8 bytes)
- optional custom alias (~100 bytes)
- expiration date (~8 bytes).
- metadata (~ 300 bytes)

500 bytes * 1B rows = 500GB -> Any Database can be used, PostgresSQL.
Database Availability: Data Replication and Database Backup
[[CQRS]] Microservice Design pattern separating read and write will allow to individually scale Read Service. Application is read frequent System.
![[Pasted image 20260425143010.png]]

Facebook is a social network which pioneered the News Feed, a product which shows recent stories from users in your social graph.
# Functional Requirements
1. Users should be able to create posts.
2. Users should be able to friend/follow people.
3. Users should be able to view a feed of posts from people they follow, _in reverse chronological order_ (newest first).
4. Users should be able to page through their feed.

**Below the line (out of scope):**
- Users should be able to like and comment on posts.
- Posts can be private or have restricted visibility.
# Non Functional Requirements
1. The system should be highly available, but we will tolerate 1 min of Post staleness (eventual consistency)
2. 1. Posting and viewing the feed should be fast,< 500ms.
3. The system should be able to handle a massive number of users (2B).
4. Users should be able to follow an unlimited number of users, users should be able to be followed by an unlimited number of users.

# Core Entities
1. **User**: A user in our system.
2. **Follow**: A uni-directional link between users in our system.
3. **Post**: A post made by a user in our system. Posts can be made by any user, and are shown in the feed of users who follow the poster.

# API
```http
POST /posts 
{
    "content": { }
}
// -> 200 OK
{
    "postId": // ...
}
```
```http
PUT /users/[id]/follow
{ }
// -> 200 OK
```
``` http
GET /feed?pageSize={size}&cursor={timestamp?}
{
    items: Post[],
    nextCursor: string
}
```

# High Level Design
## 1. Users should be able to create posts.
![[Pasted image 20260426184745.png]]
## 2. Users should be able to friend/follow people.
![[Pasted image 20260426184909.png]]
## 3. Users should be able to view a feed of posts from people they follow.
![[Pasted image 20260426185003.png]]

## 4. Users should be able to page through their feed.
1. First, we get all of the users who a given user is following.
2. Next, we get all of the posts from those users **that are older than the input timestamp**.
3. Finally, we sort _all_ those posts by time and return them to the user.

# Deep Dive
## 1) How do we handle users who are following a large number of users?
**Problem**:
If a user is following a large number of users, the queries to the Follow table will take a while to return. Once we get each of the people they're following, we'll be making a large number of queries to the Post table to build their feed. This is called **fan-out on read** — a single read request fans out to create many more requests.

**Solution**:
For users following a large number of users we can keep a PrecomputedFeed table. Instead of querying the Follow and Post tables, we'll be able to pull from this precomputed table. Then, when a new post is created, we'll simply add to the relevant feeds.
Each entry in the PrecomputedFeed table is keyed by userId and its value is a list of post IDs in reverse chronological order, limited to a small number of posts (say 200 or so).
![[Pasted image 20260426185729.png]]

## 2) How do we handle users with a large number of followers?
**Problem**:
When a user has a large number of followers we have a similar fanout problem when we create a post: we need to _write_ to millions of Feed records!
Because we chose to allow some inconsistency in our non-functional requirements, we have a short window of time (< 1 minute) to perform these writes.

### Async Workers
async workers behind a queue
Any queue will work here so long as it support at-least-once delivery of messages and is highly scalable. Amazon's Simple Queue Service (SQS) will work great here.
When a new post is created we create an entry in the SQS queue with the post ID and the creator user ID. Each worker will look up all the followers for that creator and prepend the post to the front of their feed entry.
![[Pasted image 20260426190222.png]]
**Challenge**:
The throughput of the feed workers will need to be enormous. For small accounts with limited followers, this isn't much of a problem: we'll only be writing to a few hundred feeds. For mega accounts with millions of followers, the feed workers have a lot of work to do.
## 3) How can we handle uneven reads of Posts?
But how do we solve the issue of hot keys in our Post Table?

### Post Cache with large Keyspace
insert a distributed cache between the readers of the Post table and the table itself. Since posts are very rarely edited, we can keep a long time to live (TTL) on the posts and have our cache evict posts that are least recently used (LRU). As long as our cache is big enough to house most recent posts, the vast majority of requests to the Post Table will instead hit our cache. If we have N hosts with M memory, our cache can fit as many posts as fit in N*M.

When posts are edited (not created!) we simply invalidate the cache for that post ID
![[Pasted image 20260426190751.png]]

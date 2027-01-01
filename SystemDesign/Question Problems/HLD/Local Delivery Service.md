**Core Idea**
Aggregate nearby DC inventory fast (<100ms) + place orders with strong consistency (no double booking)# Functional Requirements

# Functional Requirements
1. Customers should be able to query availability of items, deliverable in 1 hour, by location
2. Customers should be able to order multiple items at the same time.
**Below the line (out of scope)**

- Handling payments/purchases.
- Handling driver routing and deliveries.
- Search functionality and catalog APIs. (The system is strictly concerned with availability and ordering).
- Cancellations and returns.
# Non Functional Requirements
- Availability latency < 100ms for Search
- Strong consistency for **orders**: two customers should not be able to purchase the same physical product.
- Scale: ~10k DCs, ~100k items
- ~10M orders/day (~20k QPS reads)

# Core Entities
- Item
- Inventory
- Distribution Center
- Orders
- Order Item
- **Inventory**: A physical instance of an item, located at a DC. We'll sum up Inventory to determine the quantity available to a specific user for a specific Item.
- **Item**: A type of item, e.g. Cheetos. These are what our customers will actually care about.
- **DistributionCenter**: A physical location where items are stored. We'll use these to determine which items are available to a user. Inventory are stored in DCs.
- **Order**: A collection of Inventory which have been ordered by a user (and shipping/billing information).

# API
```http
GET /availability?lat=LAT&long=LONG&keyword={}&pageSize={}&pageNumber{}
->
responseBody = {
	items:{
		name:Name,
		quantity: 10
	}[]
}
```
```http
POST /order
requestBody= {
	lat:LAT,
	long:LONG,
	items:[a,b,c]
}
response = {
	Ordered = true/false
}
```
# High Level Design
## 1) Customers should be able to query availability of items
1. **Availability Service** handles requests from our users for availability given a specific location.
2. **Nearby Service** syncs with the database of nearby DCs and uses an external "Travel Time Service" to calculate travel times from DCs (potentially including traffic).
3. **Inventory Table** a replicated SQL database table which returns the inventory available for each item and DC.
![[Pasted image 20260426134500.png]]

what happens:
1. We make a request to the **Availability Service** with the user's location X and Y and any relevant filters.
2. The availability service fires a request to the **Nearby Service** with the user's location X and Y.
3. The nearby service returns us a list of DCs that can deliver to our location.
4. With the DCs available, the availability service query our database with those DC IDs.
5. We sum up the results and return them to our client.
## 2) Customers should be able to order items.
### Okay Solution: Two data stores with Distributed locks
When an order to placed we'll lock the relevant inventory records, create the order record, decrement the inventory, and release the lock.
Challenges:
- What if our service crashes after we created the order but before we decremented the inventory?
- What if two orders have overlapping inventory requirements? We might deadlock if both User1 and User2 are trying to buy A and B, but User1 has the lock for A and User2 has the lock for B - neither can proceed
### Singular Postgres Transactions
Using a singular transaction with isolation level SERIALIZABLE we can ensure that the entire transaction is atomic. This means that if two users try to order the same item at the same time, one of them will be rejected.

1. The user makes a request to the **Orders Service** to place an order for items A, B, and C.
2. The **Orders Service** makes creates a singular transaction which we submit to our Postgres leader. This transaction: a. Checks the inventory for items A, B, and C > 0. b. If any of the items are out of stock, the transaction fails. c. If all items are in stock, the transaction records the order and updates the status for inventory items A, B, and C to "ordered". d. A new row is created in the Orders table (and OrderItems table) recording the order for A, B, and C. e. The transaction is committed.
3. If the transaction succeeds, we return the order to the user.

![[Pasted image 20260426135227.png]]

# Deep Dive

## 1) Make availability lookups incorporate traffic and drive time
Use Travel time service to account for geographical structural, traffic, etc
![[Pasted image 20260426135430.png]]

## 2) Make availability lookups fast and scalable

```
Queries: 10M orders/day / (100k seconds/day) * 10 / 0.05 = 20k queries/second
```

### Query Inventory through Cache
Query Database and store in redis with TTL as low as 1 minute.
**Challenges**: Make cache sync with Database
### Postgres Read Replicas and Partitioning
Partitioning done using Region Id (Multiple DC at 1 region)
So item table and inventory tables will be normalized using Region ID. Faster Lookup.

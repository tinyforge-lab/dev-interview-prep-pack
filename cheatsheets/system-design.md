# SYSTEM DESIGN CHEAT SHEET

## 1. LOAD BALANCING
**Goal:** Distribute traffic to prevent overload and ensure high availability.

### Types
*   **L4 (Transport):** Layer 4 TCP/UDP load balancing. Fast, based on IP/Port. No HTTP inspection.
    *   *Tools:* HAProxy, LVS (Linux Virtual Server).
*   **L7 (Application):** Layer 7 HTTP/HTTPS. Inspects headers, cookies, URL path. Slower but smarter routing.
    *   *Tools:* Nginx, Envoy, Cloud Load Balancers (AWS ALB, GCP ILB).

### Algorithms
| Algorithm | Logic | Use Case |
| :--- | :--- | :--- |
| **Round Robin** | Sequential assignment to servers. | Uniform server capacity. |
| **Least Connections** | Route to server with fewest active conns. | Long-lived connections (DB, WS). |
| **IP Hash** | Hash of client IP → specific server. | Sticky sessions without cookies. |
| **Random** | Random selection. | Simple setups. |
| **Weighted RR** | Weight based on capacity. | Heterogeneous hardware. |

### Architecture Diagram
```text
Client       Load Balancer           Server Group
   |              |                        |
   +------------->|  [ Round Robin ]      |
                  |    (Nginx)            |
                  |   /        \          |
   +------------> |  S1         S2        |
   +------------> |               S3      |
```

---

## 2. CACHING STRATEGIES & CDNs
**Goal:** Reduce latency and DB load.

### Strategies
1.  **Cache-Aside (Lazy Loading):** App reads cache; miss → read DB → write Cache.
    *   *Pro:* Simple, no stale data on update. *Con:* Cache stampede risk.
2.  **Write-Through:** Write to Cache and DB simultaneously.
    *   *Pro:* Data consistency. *Con:* High latency on writes.
3.  **Write-Behind (Write-Back):** Write to Cache, async write to DB.
    *   *Pro:* Fast writes. *Con:* Risk of data loss if cache fails.
4.  **Read-Through:** App asks Cache; Cache fetches from DB if missing.

### Redis Patterns & Eviction
*   **TTL (Time To Live):** Auto-expire keys.
*   **Eviction Policies:** `no-eviction`, `allkeys-lru`, `volatile-lru` (only TTL), `LFU` (Frequency).
*   **Cache Penetration:** Check existence of non-existent key → store null/empty to prevent DB query.
*   **Cache Stampede:** Use mutex locks or probabilistic early expiration for hot keys.

### CDN (Content Delivery Network)
*   *Function:* Geo-distributed edge nodes serve static assets (images, JS).
*   *Strategy:* Pull model (fetch on first request) vs Push model (pre-upload).

---

## 3. DATABASE SCALING

### Vertical Scaling (Scale Up)
*   Add CPU/RAM to single server. Limited by hardware max; single point of failure.

### Horizontal Scaling (Scale Out)
*   **Replication:** Copy data across nodes.
    *   **Master-Slave:** Writes → Master; Reads → Slaves. Async or Sync.
    *   **Multi-Master:** Writes to multiple masters. Complex conflict resolution.
*   **Sharding (Partitioning):** Split DB by key range or hash.
    *   **Range Sharding:** Users A-C on Shard 1, D-F on Shard 2. Hotspots possible at boundaries.
    *   **Hash Sharding:** `Hash(UserID) % N`. Even distribution. Rebalancing hard on node addition.

### Diagram: Master-Slave with Replication Lag
```text
User Writes --> [Master DB] --(Async Sync)--> [Slave DB 1]
                              |--(Async Sync)--> [Slave DB 2] (Reads)
                              |-> [Slave DB N]   (Reads)
```

---

## 4. CONSISTENCY MODELS: CAP & PACELC

### CAP Theorem
*In a distributed system, you can only guarantee two of three:*
1.  **Consistency (C):** All nodes see same data at same time.
2.  **Availability (A):** Every request gets response (no failure).
3.  **Partition Tolerance (P):** System works despite network splits between nodes.

*   *CP Systems:* MongoDB, HBase, ZooKeeper. Sacrifice A during partition.
*   *AP Systems:* Cassandra, DynamoDB, Redis. Sacrifice C during partition.

### PACELC Theorem
*Extends CAP for normal conditions.*
**If Partition (P) → Choose (A or C)**
**Else (Else, E) → Choose (L or A)** *(Latency vs Consistency)*
*   *SQL:* CP / CA (during partition) / L (normal: strong consistency > latency).
*   *NoSQL:* AP / LA (during partition) / L (normal: low latency > consistency).

---

## 5. MICROSERVICES PATTERNS

### API Gateway
*   **Role:** Single entry point. Handles Auth, Routing, Rate Limiting, SSL Termination.
*   *Tools:* Kong, Nginx, Spring Cloud Gateway.

### Service Mesh
*   **Role:** Infrastructure layer for service-to-service comms (mTLS, Observability). Decouples logic from code.
*   *Components:* Sidecar proxies (Envoy), Control Plane (Istio, Linkerd).

### Circuit Breaker
*   **Goal:** Prevent cascading failures.
*   *States:* Closed (OK) → Open (Fail fast) → Half-Open (Test health).
*   *Pattern:* Retry with exponential backoff + Fallback mechanism.

### Saga Pattern (Distributed Transactions)
*   *Choreography:* Services emit events; others listen and act locally. No coordinator.
*   *Orchestration:* Central coordinator tells services to commit or rollback compensation actions.

---

## 6. MESSAGE QUEUES (MQ)

| Feature | **Kafka** | **RabbitMQ** |
| :--- | :--- | :--- |
| **Type** | Log-based Distributed Commit Log | Traditional Message Broker |
| **Throughput** | Extremely High (Millions/sec) | Moderate (Thousands/sec) |
| **Latency** | Low but not ultra-low | Ultra-Low Priority Queues |
| **Routing** | Pub/Sub, Logs | Complex (Exchange Types: Direct, Topic, Fanout) |
| **Durability** | Replication (Zookeeper/KRaft) | Persistent Queues on Disk |
| **Use Case** | Event Sourcing, Streaming Logs, Big Data | Task Queueing, Routing Logic |

### Diagram: Consumer Groups
```text
Producer --> [ Topic ] --> [ Broker 1 ] --> [ Consumer Group A ]
                             [ Broker 2 ]     (Reads all msgs)
                                                        [ Consumer Group B ]
                                                        (Reads all msgs)
```

---

## 7. SQL vs NoSQL DECISION MATRIX

| Criteria | **Choose SQL** | **Choose NoSQL** |
| :--- | :--- | :--- |
| **Data Structure** | Highly structured, relational | Semi-structured, unstructured |
| **Schema** | Static/Rigid (Migrations required) | Dynamic/Flexible (On-write) |
| **Transactions** | ACID compliance critical | Eventual consistency acceptable |
| **Scale Type** | Vertical or controlled Horizontal | Massive Horizontal Scale |
| **Querying** | Complex Joins, Aggregations | Key-Value lookups, Simple Queries |
| **Examples** | PostgreSQL, MySQL, Oracle | MongoDB (Doc), Redis (KV), Cassandra (Wide) |

---

## 8. CONSISTENT HASHING
**Problem:** Standard hashing re-shards data on node addition/removal (`(N+1)` nodes → `(N+1)` buckets).
**Solution:** Ring topology to minimize redistribution.

### Logic
1.  Map keys and servers onto a circle (0-2^32 - 1) using hash function.
2.  Assign key to next server clockwise on the ring.
3.  **Virtual Nodes:** Split physical nodes into multiple points on ring for better load balancing.
4.  **Rebalancing:** Only keys between removed node and previous node need moving.

### Diagram: Hash Ring
```text
      Key A
         |
    [Node B]----[Key C]----[Node D]
       \                        /
        \                      /
         ----------------------
               Node E
```

---

## 9. RATE LIMITING ALGORITHMS

### Token Bucket
*   **Logic:** Bucket fills at constant rate `R`. Requests consume tokens. If bucket empty, reject.
*   **Pros:** Allows bursting (up to bucket size). Smooths traffic.
*   **Cons:** Can allow bursts that spike downstream services if not tuned.

### Sliding Window Log / Counter
*   **Logic:** Count requests in time window `T`.
    *   *Fixed:* Resets every T seconds. Edge case: 2x load at boundary.
    *   *Sliding:* Smoothes boundary by blending current + previous partial windows.
*   **Pros:** Precise control over rate within any window.

### Leaky Bucket
*   **Logic:** Requests pour in (variable), leak out at constant rate `R`. Overflow drops requests.
*   **Pros:** Strictly smooths output traffic. Good for protecting downstream services.
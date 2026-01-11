# Distributed Systems - HLD Questions

These questions focus on designing distributed, multi-service systems with emphasis on scalability, consistency, and fault tolerance.

## 1. Design a Distributed Message Queue (like Kafka)

### Problem Statement
Design a distributed message queue system that can handle millions of messages per second, support multiple producers and consumers, and guarantee message ordering and durability.

### Why This Question?
- **Frequency**: Common for senior roles. Tests deep understanding of distributed systems.
- **Relevance**: Message queues are fundamental to microservices. Understanding their design is crucial.
- **Interview Value**: Demonstrates knowledge of partitioning, replication, and distributed coordination.

### Requirements

**Functional:**
- Produce messages to topics
- Consume messages from topics
- Support multiple topics
- Message ordering within partition
- At-least-once delivery guarantee

**Non-Functional:**
- Handle 1M+ messages/second
- Low latency (< 10ms)
- High durability (persist to disk)
- Horizontal scalability
- Fault tolerance

### Scale Estimation

- **Messages**: 1M per second
- **Topics**: 10K topics
- **Partitions**: 100K partitions
- **Storage**: 1KB per message = 1GB/second = 86TB/day
- **Retention**: 7 days = 600TB

### High-Level Design

```
Producers → Load Balancer → Broker Cluster → Partitions → Consumers
                              ↓
                         Replication (Leader-Follower)
                              ↓
                         Persistent Storage
```

**Components:**
1. **Brokers**: Store and serve messages
2. **Topics**: Logical message streams
3. **Partitions**: Physical division of topics
4. **Producers**: Write messages
5. **Consumers**: Read messages
6. **ZooKeeper/Coordination**: Metadata management

### Detailed Design

**1. Topic and Partitioning:**
- Topic divided into partitions
- Messages distributed to partitions (round-robin or key-based)
- Each partition stored on one broker (with replicas)

**2. Message Storage:**
- Append-only log per partition
- Segmented files (log segments)
- Index files for fast lookup
- Compression for efficiency

**3. Replication:**
- Leader-follower model
- Replication factor (e.g., 3)
- Leader handles reads/writes
- Followers replicate from leader
- Leader election on failure

**4. Producer:**
- Send messages to partition leader
- Acknowledgment modes (none, leader, all replicas)
- Retry on failure
- Batching for efficiency

**5. Consumer:**
- Consumer groups for parallel processing
- Each partition consumed by one consumer in group
- Offset tracking (committed offsets)
- Pull-based model

**6. Durability:**
- Write to disk (fsync)
- Replication for redundancy
- Commit log for durability

### Scalability

**Horizontal Scaling:**
- Add more brokers
- Rebalance partitions
- Scale consumers independently

**Performance:**
- Batching messages
- Compression
- Zero-copy for network I/O
- Sequential disk writes

**Fault Tolerance:**
- Replication (survive broker failures)
- Leader election
- Consumer group rebalancing

### Trade-offs

- **Consistency vs Availability**: Choose based on use case
- **Throughput vs Latency**: Batching improves throughput but increases latency
- **Durability vs Performance**: fsync ensures durability but slower

---

## 2. Design a Distributed Cache with Consistency

### Problem Statement
Design a distributed cache system that maintains consistency across multiple cache nodes while handling high read/write traffic and node failures.

### Why This Question?
- **Frequency**: Common. Tests understanding of consistency models and distributed coordination.
- **Relevance**: Distributed caching is essential for scalable systems. Consistency is challenging.
- **Interview Value**: Demonstrates knowledge of CAP theorem, consistency protocols, and conflict resolution.

### Requirements

**Functional:**
- Get, Set, Delete operations
- TTL support
- Consistency guarantees

**Non-Functional:**
- Handle 10M+ ops/second
- Low latency (< 5ms)
- High availability (99.9%)
- Consistency model (eventual or strong)

### Scale Estimation

- **QPS**: 10M operations/second
- **Data**: 1TB across cluster
- **Nodes**: 100+ cache nodes
- **Replication**: 3x replication factor

### High-Level Design

```
Client → Load Balancer → Cache Cluster (Sharded + Replicated)
                              ↓
                         Consistency Protocol
                              ↓
                         Conflict Resolution
```

**Components:**
1. **Cache Nodes**: Store key-value pairs
2. **Sharding**: Distribute keys across nodes
3. **Replication**: Replicate data for availability
4. **Consistency Protocol**: Maintain consistency
5. **Coordination Service**: Manage cluster state

### Detailed Design

**1. Sharding:**
- Consistent hashing for key distribution
- Virtual nodes for load balancing
- Rehashing on node addition/removal

**2. Replication:**
- Replication factor (e.g., 3)
- Primary-secondary model
- Writes go to primary, replicate to secondaries

**3. Consistency Models:**

**Strong Consistency:**
- Read from primary
- Write to primary + wait for replication
- Slower but consistent

**Eventual Consistency:**
- Read from any replica
- Write to primary, async replication
- Faster but may see stale data

**4. Consistency Protocols:**

**Quorum-based:**
- Write to W replicas, read from R replicas
- W + R > N (N = replication factor)
- Example: W=2, R=2, N=3

**Vector Clocks:**
- Track causality of updates
- Resolve conflicts using vector clocks

**5. Conflict Resolution:**
- Last-write-wins (timestamp)
- Version vectors
- Application-specific merge

**6. Failure Handling:**
- Detect node failures
- Promote secondary to primary
- Replicate to new secondary

### Scalability

**Horizontal Scaling:**
- Add more cache nodes
- Rebalance using consistent hashing
- No downtime with virtual nodes

**Performance:**
- In-memory storage
- Network optimization
- Batch operations

**Availability:**
- Replication for fault tolerance
- Automatic failover
- Health checks

### Trade-offs

- **Consistency vs Availability**: CAP theorem trade-off
- **Strong vs Eventual Consistency**: Performance vs correctness
- **Synchronous vs Async Replication**: Consistency vs latency

---

## 3. Design a Distributed Lock Service

### Problem Statement
Design a distributed lock service that allows multiple processes across different machines to acquire and release locks. Support lock expiration and automatic release.

### Why This Question?
- **Frequency**: Common for distributed systems roles. Tests understanding of coordination.
- **Relevance**: Distributed locks are essential for coordination in distributed systems.
- **Interview Value**: Demonstrates knowledge of consensus algorithms and fault tolerance.

### Requirements

**Functional:**
- Acquire lock (blocking or non-blocking)
- Release lock
- Lock expiration (auto-release)
- Lock renewal (extend expiration)

**Non-Functional:**
- High availability
- Low latency (< 10ms)
- Handle 100K+ lock operations/second
- Fault tolerance

### Scale Estimation

- **Lock Operations**: 100K per second
- **Active Locks**: 1M concurrent locks
- **Lock Duration**: Average 1 second
- **Nodes**: 10+ coordination nodes

### High-Level Design

```
Client → Lock Service Cluster → Consensus Protocol (Raft/Paxos)
                                    ↓
                               Lock Storage
                                    ↓
                               Lease Management
```

**Components:**
1. **Lock Service**: Manages lock operations
2. **Consensus Protocol**: Ensure consistency (Raft, Paxos)
3. **Lock Storage**: Store lock state
4. **Lease Manager**: Handle expiration and renewal

### Detailed Design

**1. Lock Acquisition:**
- Client requests lock with key and TTL
- Service checks if lock available
- If available, grant lock with expiration
- If not, queue request or return failure

**2. Lock Storage:**
- Store: lock_key → {owner, expiration_time, version}
- Use consensus protocol for consistency
- Replicate across nodes

**3. Lock Expiration:**
- TTL-based expiration
- Background process checks expired locks
- Auto-release expired locks

**4. Lock Renewal:**
- Client renews lock before expiration
- Update expiration time
- Validate ownership

**5. Consensus Protocol:**

**Raft:**
- Leader handles all writes
- Replicate to followers
- Leader election on failure

**Paxos:**
- Consensus algorithm
- More complex but proven

**6. Lock Release:**
- Validate ownership
- Delete lock entry
- Notify waiting clients

### Scalability

**Sharding:**
- Shard locks by key
- Each shard managed by consensus group
- Distribute load

**Performance:**
- In-memory storage for active locks
- Batch operations
- Connection pooling

**Availability:**
- Replication via consensus
- Automatic failover
- Quorum-based operations

### Trade-offs

- **Blocking vs Non-blocking**: Blocking simpler, non-blocking more scalable
- **Lease Duration**: Shorter = more renewal traffic, longer = slower failure detection
- **Consistency Protocol**: Raft simpler, Paxos more flexible

---

## 4. Design a Distributed File Storage System

### Problem Statement
Design a distributed file storage system (like GFS/HDFS) that can store petabytes of data across thousands of machines, handle failures, and support concurrent reads and writes.

### Why This Question?
- **Frequency**: Common for storage/system roles. Tests understanding of large-scale storage.
- **Relevance**: Distributed file systems are fundamental to big data and cloud storage.
- **Interview Value**: Demonstrates knowledge of data replication, chunking, and fault tolerance.

### Requirements

**Functional:**
- Store files (any size)
- Read files
- Write files (append and overwrite)
- Delete files
- List directory

**Non-Functional:**
- Store petabytes of data
- Handle 10K+ concurrent clients
- High availability (99.9%)
- Fault tolerance (survive node failures)

### Scale Estimation

- **Storage**: 100PB
- **Files**: Billions of files
- **Chunk Size**: 64MB
- **Nodes**: 10K+ data nodes
- **Concurrent Clients**: 10K+

### High-Level Design

```
Client → Name Node (Metadata) → Data Nodes (Chunks)
              ↓
         Replication (3x)
              ↓
         Chunk Servers
```

**Components:**
1. **Name Node**: Manages metadata (file to chunk mapping)
2. **Data Nodes**: Store file chunks
3. **Chunk Servers**: Serve chunks to clients
4. **Replication**: Replicate chunks for fault tolerance

### Detailed Design

**1. File Chunking:**
- Split files into fixed-size chunks (e.g., 64MB)
- Each chunk stored on multiple data nodes
- Chunk identified by unique ID

**2. Metadata Management:**
- Name Node stores: filename → [chunk_ids]
- Chunk ID → [data_node_locations]
- Metadata in memory for fast access
- Periodic checkpointing to disk

**3. File Write:**
- Client requests write
- Name Node allocates chunks and data nodes
- Client writes directly to data nodes (pipeline)
- Data nodes replicate to other nodes
- Name Node updates metadata after write

**4. File Read:**
- Client requests read
- Name Node returns chunk locations
- Client reads directly from data nodes
- Parallel reads from multiple nodes

**5. Replication:**
- Default replication factor: 3
- Replicate chunks across racks/data centers
- Re-replicate on node failure
- Balance replication load

**6. Fault Tolerance:**
- Replication for data durability
- Name Node replication (standby)
- Automatic re-replication on failure
- Heartbeat to detect failures

### Scalability

**Horizontal Scaling:**
- Add more data nodes
- Scale metadata (shard namespace)
- Distribute chunks evenly

**Performance:**
- Parallel reads/writes
- Client directly talks to data nodes
- Metadata caching

**Availability:**
- Replication (survive node failures)
- Name Node high availability
- Automatic recovery

### Trade-offs

- **Chunk Size**: Larger = fewer metadata, smaller = better parallelism
- **Replication Factor**: Higher = more durability, lower = less storage
- **Metadata Location**: Centralized = simpler, distributed = more scalable

---

## 📝 Practice Tips

1. **Understand CAP Theorem**: Every distributed system makes trade-offs
2. **Think About Failures**: What happens when nodes fail?
3. **Consistency Models**: Choose appropriate consistency level
4. **Partitioning**: How to distribute data and load
5. **Replication**: For availability and durability
6. **Coordination**: Consensus protocols for consistency

---

## 🔗 Related Resources

- [Scaling Systems](./../Scaling-Systems/Questions.md)
- [Storage Systems](./../Storage-Systems/Questions.md)
- [Distributed Systems Fundamentals](../../04-Study-Roadmap/Distributed-Systems.md)

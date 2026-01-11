# Storage Systems - HLD Questions

These questions focus on designing storage systems that can handle massive scale, ensure durability, and provide high performance.

## 1. Design a Distributed Database

### Problem Statement
Design a distributed database system that can store petabytes of data, handle millions of queries per second, and maintain consistency across multiple data centers.

### Why This Question?
- **Frequency**: Common for database/storage roles. Tests deep understanding of database internals.
- **Relevance**: Distributed databases are fundamental to modern applications. Understanding their design is crucial.
- **Interview Value**: Demonstrates knowledge of partitioning, replication, consistency, and query optimization.

### Requirements

**Functional:**
- Store and retrieve data
- Support transactions (ACID)
- Query language support
- Indexing for fast queries

**Non-Functional:**
- Store petabytes of data
- Handle 1M+ queries/second
- Low latency (< 10ms for reads)
- High availability (99.99%)
- Consistency guarantees

### Scale Estimation

- **Data**: 100PB
- **QPS**: 1M queries/second
- **Nodes**: 10K+ database nodes
- **Replication**: 3x replication factor
- **Storage per Node**: 10TB

### High-Level Design

```
Client → Query Router → Shard Cluster → Replication Group
            ↓
        Metadata Service
            ↓
        Transaction Coordinator
```

**Components:**
1. **Query Router**: Routes queries to appropriate shards
2. **Shard Cluster**: Partitioned data across nodes
3. **Replication Group**: Replicate data for availability
4. **Metadata Service**: Track shard locations and schema
5. **Transaction Coordinator**: Handle distributed transactions

### Detailed Design

**1. Data Partitioning (Sharding):**
- Partition by key (user_id, etc.)
- Consistent hashing for distribution
- Range-based or hash-based partitioning
- Rebalance on node addition/removal

**2. Replication:**
- Master-slave replication
- Replication factor: 3
- Synchronous replication for strong consistency
- Asynchronous for better performance

**3. Consistency Models:**
- **Strong Consistency**: Read from master, write to master + replicas
- **Eventual Consistency**: Read from any replica, async replication
- **Read Your Writes**: Read from master after write

**4. Transaction Management:**
- Two-Phase Commit (2PC) for distributed transactions
- Transaction coordinator manages commit process
- Handle failures and rollbacks

**5. Query Processing:**
- Parse and optimize queries
- Route to appropriate shards
- Aggregate results from multiple shards
- Cache query results

**6. Indexing:**
- Primary index on partition key
- Secondary indexes (may need to query multiple shards)
- Distributed index maintenance

### Scalability

**Horizontal Scaling:**
- Add more shards
- Rebalance data
- Scale query routers

**Performance:**
- Read replicas for read scaling
- Query caching
- Connection pooling
- Batch operations

**Availability:**
- Replication for fault tolerance
- Automatic failover
- Health checks and monitoring

### Trade-offs

- **Consistency vs Availability**: CAP theorem trade-off
- **Partitioning Strategy**: Range vs Hash (range better for range queries, hash better for distribution)
- **Replication**: Sync vs Async (consistency vs performance)

---

## 2. Design an Object Storage System (like S3)

### Problem Statement
Design an object storage system that can store billions of objects, handle millions of requests per second, and provide durability and availability guarantees.

### Why This Question?
- **Frequency**: Common for cloud/storage roles. Tests understanding of large-scale storage.
- **Relevance**: Object storage is fundamental to cloud services. Understanding its design is essential.
- **Interview Value**: Demonstrates knowledge of distributed storage, erasure coding, and metadata management.

### Requirements

**Functional:**
- Store objects (PUT)
- Retrieve objects (GET)
- Delete objects (DELETE)
- List objects in bucket
- Support large objects (multi-part upload)

**Non-Functional:**
- Store exabytes of data
- Handle 10M+ requests/second
- 99.999999999% (11 9's) durability
- 99.99% availability
- Low latency (< 100ms)

### Scale Estimation

- **Objects**: 100B+ objects
- **Storage**: 1EB
- **QPS**: 10M requests/second
- **Object Size**: Average 1MB, max 5GB
- **Storage Nodes**: 100K+ nodes

### High-Level Design

```
Client → Load Balancer → API Servers → Metadata Service
                              ↓
                         Storage Nodes (Data)
                              ↓
                         Erasure Coding / Replication
```

**Components:**
1. **API Servers**: Handle HTTP requests (PUT, GET, DELETE)
2. **Metadata Service**: Store object metadata (name, size, location)
3. **Storage Nodes**: Store object data
4. **Erasure Coding**: For durability and efficiency
5. **Load Balancer**: Distribute requests

### Detailed Design

**1. Object Storage:**
- Objects stored as key-value pairs
- Key: bucket/object path
- Value: object data
- Metadata separate from data

**2. Data Durability:**
- **Replication**: Store 3+ copies (simple but storage expensive)
- **Erasure Coding**: Split into chunks with parity (storage efficient)
- Example: 10 data chunks + 4 parity = can lose any 4 chunks

**3. Metadata Management:**
- Separate metadata service (fast lookup)
- Store: object_key → {size, checksum, storage_locations, timestamps}
- Indexed for fast queries
- Replicated for availability

**4. Object Retrieval:**
- Client requests object by key
- Metadata service returns storage locations
- Client or API server fetches from storage nodes
- Parallel fetch from multiple nodes for large objects

**5. Multi-Part Upload:**
- Split large objects into parts
- Upload parts in parallel
- Combine parts on server
- Resume interrupted uploads

**6. Data Distribution:**
- Consistent hashing for object placement
- Distribute across data centers
- Replicate across regions

### Scalability

**Horizontal Scaling:**
- Add more storage nodes
- Scale API servers independently
- Shard metadata service

**Performance:**
- CDN for popular objects
- Caching at multiple levels
- Parallel reads for large objects

**Durability:**
- Erasure coding (survive multiple node failures)
- Geographic replication
- Regular integrity checks

### Trade-offs

- **Replication vs Erasure Coding**: Replication simpler, erasure coding more storage efficient
- **Metadata Location**: Centralized vs Distributed (centralized simpler, distributed more scalable)
- **Consistency**: Strong vs Eventual (strong for critical data, eventual for better performance)

---

## 3. Design a Time-Series Database

### Problem Statement
Design a time-series database optimized for storing and querying time-stamped data points. Support high write throughput, efficient storage, and time-range queries.

### Why This Question?
- **Frequency**: Common for monitoring/analytics roles. Tests understanding of specialized databases.
- **Relevance**: Time-series data is common (metrics, IoT, financial data). Requires specialized design.
- **Interview Value**: Demonstrates knowledge of data compression, indexing strategies, and query optimization.

### Requirements

**Functional:**
- Write time-series data points
- Query by time range
- Aggregate queries (sum, average, max, min)
- Support multiple metrics/series

**Non-Functional:**
- Handle 1M+ writes/second
- Store years of data efficiently
- Fast time-range queries (< 100ms)
- Compress old data

### Scale Estimation

- **Data Points**: 1B per day
- **Metrics**: 1M unique time series
- **Retention**: 2 years = 730B data points
- **Storage**: 100 bytes per point = 73TB
- **Write QPS**: 1M writes/second

### High-Level Design

```
Writers → Ingest Service → Time-Series Storage → Compression
                              ↓
                         Index (by metric + time)
                              ↓
                         Query Service
```

**Components:**
1. **Ingest Service**: Accept and buffer writes
2. **Time-Series Storage**: Store data points efficiently
3. **Index**: Index by metric and time
4. **Compression**: Compress old data
5. **Query Service**: Handle time-range queries

### Detailed Design

**1. Data Model:**
- Time series: metric_name + tags → data points
- Data point: timestamp + value
- Tags for filtering (host, region, etc.)

**2. Storage Structure:**
- Store data points in time-ordered chunks
- One file/chunk per time series per time window (e.g., 1 hour)
- Append-only writes (immutable chunks)
- Compress chunks when closed

**3. Indexing:**
- Index: metric_name → [chunk_locations]
- Time-based index for fast range queries
- In-memory index for hot data
- Disk-based index for cold data

**4. Write Path:**
- Buffer writes in memory
- Flush to disk periodically (every N seconds or M points)
- Create new chunk when time window closes
- Update index

**5. Query Path:**
- Parse query (metric, time range, aggregation)
- Find relevant chunks from index
- Read and decompress chunks
- Filter and aggregate data
- Return results

**6. Compression:**
- Compress closed chunks
- Use time-series specific compression (delta encoding, etc.)
- Move old data to cold storage
- Delete data beyond retention period

### Scalability

**Horizontal Scaling:**
- Shard by metric or time
- Distribute chunks across nodes
- Scale ingest and query services independently

**Performance:**
- Batch writes
- Compression reduces I/O
- Caching hot chunks
- Parallel query execution

**Storage Efficiency:**
- Compression (10x+ reduction)
- Downsampling old data
- Tiered storage (hot, warm, cold)

### Trade-offs

- **Write Latency vs Throughput**: Batching improves throughput but increases latency
- **Storage vs Query Speed**: More compression = less storage but slower queries
- **Retention vs Cost**: Longer retention = more storage cost

---

## 📝 Practice Tips

1. **Understand Data Access Patterns**: Read-heavy vs write-heavy
2. **Think About Durability**: How to ensure data isn't lost
3. **Consider Consistency**: What consistency level is needed?
4. **Storage Efficiency**: Compression, deduplication, tiering
5. **Query Performance**: Indexing, caching, query optimization
6. **Fault Tolerance**: Replication, erasure coding, backups

---

## 🔗 Related Resources

- [Scaling Systems](./../Scaling-Systems/Questions.md)
- [Distributed Systems](./../Distributed-Systems/Questions.md)
- [Database Design](../../04-Study-Roadmap/Database-Design.md)

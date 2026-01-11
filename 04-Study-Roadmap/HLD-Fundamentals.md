# HLD Fundamentals - From System Design Article

Based on the comprehensive Medium article, here are the essential HLD fundamentals every SDE2 should know.

## 🖥️ What is a Server?

A server is a physical machine where your application code runs. When you access `http://localhost:8080`, localhost resolves to `127.0.0.1` (your local machine's IP).

**Key Concepts:**
- **IP Address**: Logical address unique to each device
- **Port**: Identifies which application on the server (e.g., 8080, 443 for HTTPS)
- **Domain Name**: Human-readable name pointing to IP (e.g., `abc.com` → `35.154.33.64`)
- **DNS**: Domain Name Service resolves domain names to IP addresses
- **Deployment**: Putting application code on a cloud provider's virtual machine (e.g., AWS EC2)

## ⚡ Latency and Throughput

### Latency
- **Definition**: Time taken for a single request to travel from client to server and back
- **Measured in**: Milliseconds (ms)
- **Example**: If a webpage loads in 200ms, latency is 200ms
- **Round Trip Time (RTT)**: Total time for request + response (often used interchangeably with latency)

### Throughput
- **Definition**: Number of requests the system can handle per second
- **Measured in**: Requests per second (RPS) or Transactions per second (TPS)
- **High Throughput**: System can process many requests concurrently
- **Low Throughput**: System struggles with concurrent requests

**Goal**: High throughput + Low latency

**Analogy**: 
- Latency = Time for one car to travel (10 minutes)
- Throughput = Number of cars on highway per hour (1,000 cars)

## 📈 Scaling and Its Types

### Why Scale?
When traffic increases, your website may crash. Scaling increases system capacity to handle more load.

### Types of Scaling

#### 1. Vertical Scaling (Scale Up/Down)
- **Definition**: Increase specs (RAM, CPU, Storage) of the same machine
- **Use Cases**: SQL databases, stateful applications
- **Limitation**: Can't scale infinitely (hits hardware limits)

#### 2. Horizontal Scaling (Scale Out/In)
- **Definition**: Add more machines and distribute load
- **Requirement**: Load balancer to route traffic
- **How it works**: 
  - Clients hit load balancer (not servers directly)
  - Load balancer routes to least busy server
  - Distributes load evenly across machines
- **Most Common**: Used in real-world systems

**Example**: 8 clients, 2 machines → Load balancer sends 4 clients to each machine

## 🤖 Auto Scaling

**Problem**: Traffic varies. Running max servers all time wastes money.

**Solution**: Auto Scaling
- Dynamically change number of servers based on traffic
- Monitor metrics (CPU usage, request count)
- Launch new instances when threshold exceeded (e.g., CPU > 90%)
- Terminate instances when traffic decreases

**Benefits**:
- Cost-effective (pay only for what you use)
- Handles traffic spikes automatically
- No manual intervention needed

## 📊 Back-of-the-Envelope Estimation

Essential skill for system design interviews. Spend 5 minutes (max) on this.

### Power of 2/10 Reference Table

| Power of 2 | Approximate Value | Power of 10 | Full Name | Short Name |
|------------|-------------------|-------------|-----------|------------|
| 2^10 | 1 Thousand | 10^3 | 1 Kilobyte | 1 KB |
| 2^20 | 1 Million | 10^6 | 1 Megabyte | 1 MB |
| 2^30 | 1 Billion | 10^9 | 1 Gigabyte | 1 GB |
| 2^40 | 1 Trillion | 10^12 | 1 Terabyte | 1 TB |
| 2^50 | 1 Quadrillion | 10^15 | 1 Petabyte | 1 PB |

### What to Calculate

1. **Load Estimation**
   - Daily Active Users (DAU)
   - Reads per day
   - Writes per day
   - Requests per second (QPS)

2. **Storage Estimation**
   - Data size per entity
   - Total entities
   - Retention period
   - Total storage needed

3. **Resource Estimation**
   - CPU cores needed
   - Servers needed
   - Bandwidth required

### Example: Twitter Estimation

**Load Estimation:**
- DAU: 100 million
- Tweets per user: 10/day
- Reads per user: 1,000/day

**Writes**: 100M × 10 = 1 billion tweets/day
**Reads**: 100M × 1,000 = 100 billion reads/day

**Storage Estimation:**
- Tweet size: 200 chars × 2 bytes = 400 bytes ≈ 500 bytes
- Photos: 10% of tweets, 2MB each
- Daily storage: (500 bytes × 1B) + (2MB × 100M) ≈ 1 PB/day

**Resource Estimation:**
- QPS: 10,000 requests/second
- Processing time: 10ms per request
- CPU time needed: 10,000 × 10ms = 100,000 ms/second
- Cores needed: 100,000 / 1,000 = 100 cores
- Servers (4 cores each): 100 / 4 = 25 servers

## 🎯 CAP Theorem

**Fundamental trade-off in distributed systems.**

### The Three Properties

1. **Consistency (C)**: Every read returns the same result from any node. All nodes have same data.
2. **Availability (A)**: System always responds, even if some nodes fail.
3. **Partition Tolerance (P)**: System continues operating despite network failures between nodes.

### The Theorem

**You can only guarantee 2 out of 3 properties simultaneously.**

- ✅ **CA**: Possible (but not practical for distributed systems)
- ✅ **CP**: Consistency + Partition Tolerance
- ✅ **AP**: Availability + Partition Tolerance
- ❌ **CAP**: Impossible

### Why Not All Three?

**Network partitions are inevitable in distributed systems.**

**Scenario**: Network partition separates node B from A and C.

- **Choose Availability (AP)**: Continue serving. B can't sync with A & C → Inconsistent data
- **Choose Consistency (CP)**: Stop serving until partition resolved → System unavailable

### When to Choose What?

- **CP (Consistency)**: Banking, payments, stock trading (data must be accurate)
- **AP (Availability)**: Social media, content delivery (stale data acceptable)

## 💾 Database Scaling

### Step-by-Step Scaling Approach

Start simple, scale only when needed. Don't over-engineer.

### 1. Indexing

**Problem**: Full table scan is slow (O(N))

**Solution**: Create index on frequently queried columns
- Database creates B-tree data structure
- Search becomes O(log N) instead of O(N)
- One line of syntax to enable

**When to Use**: Columns used in WHERE clauses, JOIN conditions

### 2. Partitioning

**Definition**: Break large table into smaller tables

**Types**:
- **Horizontal Partitioning**: Split rows (e.g., by date, region)
- **Vertical Partitioning**: Split columns (e.g., frequently vs rarely accessed)

**Benefits**: Faster queries (search smaller tables)

### 3. Master-Slave Architecture

**Setup**:
- **Master**: Handles all writes
- **Slaves**: Replicate data from master, handle reads

**Benefits**:
- Read scaling (multiple slaves)
- Fault tolerance (if master fails, promote slave)

**Limitation**: Master is single point of failure for writes

### 4. Multi-Master Setup

**Definition**: Multiple masters, all can handle writes

**Benefits**: No single point of failure

**Challenge**: Conflict resolution when same data written to different masters

### 5. Database Sharding

**Definition**: Split database into multiple smaller databases (shards)

**How it Works**:
- Partition data by key (e.g., user_id)
- Each shard on different server
- Route requests to appropriate shard

**Sharding Strategies**:
- **Range-based**: User 1-1000 → Shard 1, User 1001-2000 → Shard 2
- **Hash-based**: Hash(user_id) % num_shards → Shard number

**Disadvantages**:
- Cross-shard queries are complex
- Rebalancing data is difficult
- No joins across shards

## 🗄️ SQL vs NoSQL

### SQL Databases

**Characteristics**:
- Structured data (tables, rows, columns)
- ACID properties (Atomicity, Consistency, Isolation, Durability)
- Fixed schema
- Relationships (foreign keys, joins)

**Examples**: MySQL, PostgreSQL, Oracle

**When to Use**:
- Complex queries with joins
- Transactions requiring ACID
- Structured, relational data
- Data integrity critical

### NoSQL Databases

**Types**:
- **Document**: MongoDB (JSON-like documents)
- **Key-Value**: Redis, DynamoDB
- **Column-family**: Cassandra, HBase
- **Graph**: Neo4j

**Characteristics**:
- Flexible schema
- Horizontal scaling easier
- High performance for simple queries
- Eventual consistency (usually)

**When to Use**:
- Unstructured/semi-structured data
- High write throughput
- Horizontal scaling needed
- Simple queries (no complex joins)

### Scaling Comparison

**SQL**: 
- Vertical scaling (scale up)
- Horizontal scaling complex (sharding difficult)

**NoSQL**:
- Horizontal scaling (scale out)
- Designed for distributed systems

## 🏗️ Microservices vs Monolith

### Monolith

**Definition**: Single application containing all functionality

**Characteristics**:
- All code in one codebase
- Single deployment
- Shared database
- Easier to develop initially

**Limitations**:
- Hard to scale individual components
- Technology lock-in
- Single point of failure
- Difficult to maintain as it grows

### Microservices

**Definition**: Application broken into small, independent services

**Characteristics**:
- Each service has own codebase, database
- Independent deployment
- Communicate via APIs
- Can use different technologies

**Benefits**:
- Scale services independently
- Technology flexibility
- Fault isolation
- Team autonomy

**Challenges**:
- Service communication complexity
- Distributed system challenges
- Data consistency
- Network latency
- Operational complexity

### When to Use Microservices?

- Large team
- Different scaling needs per feature
- Need technology diversity
- Services can be independently developed

### Client Communication

**API Gateway Pattern**:
- Single entry point for clients
- Routes requests to appropriate microservice
- Handles cross-cutting concerns (auth, rate limiting)

## 🔄 Load Balancer Deep Dive

### Why Load Balancer?

- Distribute traffic across multiple servers
- Clients don't need to know about individual servers
- Route to least busy server
- Health checks and failover

### Load Balancer Algorithms

1. **Round Robin**: Distribute requests sequentially
2. **Least Connections**: Route to server with fewest active connections
3. **Weighted Round Robin**: Round robin with server capacity weights
4. **IP Hash**: Route based on client IP (session affinity)

### Types

- **Layer 4 (Transport)**: Routes based on IP and port
- **Layer 7 (Application)**: Routes based on HTTP headers, content

## 💨 Caching

### Introduction

**Definition**: Store frequently accessed data in fast storage (memory)

**Benefits**:
- Reduce database load
- Faster response times
- Lower latency
- Cost reduction

### Types of Caches

1. **Application Cache**: In-memory cache (Redis, Memcached)
2. **CDN Cache**: Edge caching for static content
3. **Database Cache**: Query result caching
4. **Browser Cache**: Client-side caching

### Redis Deep Dive

**What is Redis?**
- In-memory data store
- Key-value database
- Supports data structures (strings, lists, sets, hashes)

**Use Cases**:
- Session storage
- Real-time analytics
- Caching
- Message broker
- Rate limiting

**Features**:
- TTL (Time To Live)
- Persistence options
- Pub/Sub
- Atomic operations

## 📦 Blob Storage

### What is a Blob?

**Blob**: Binary Large Object (images, videos, documents)

### Why Blob Storage?

- Databases not efficient for large files
- Separate storage for files
- Scalable and cost-effective

### AWS S3

**Features**:
- Unlimited storage
- 99.999999999% (11 9's) durability
- Versioning
- Lifecycle policies
- Access control

**Use Cases**:
- Static website hosting
- Backup and archive
- Media storage
- Data lakes

## 🌐 Content Delivery Network (CDN)

### Introduction

**Definition**: Distributed network of servers delivering content from nearest location

### How CDN Works

1. User requests content
2. CDN checks if content cached at edge
3. If cached: Serve from edge (fast)
4. If not: Fetch from origin, cache, then serve

### Key Concepts

- **Edge Servers**: Servers close to users
- **Origin Server**: Original content source
- **Cache Hit**: Content found in CDN
- **Cache Miss**: Content fetched from origin
- **TTL**: How long content cached

### Benefits

- Reduced latency
- Lower origin server load
- Better user experience globally
- Cost savings on bandwidth

## 📨 Message Broker

### Asynchronous Programming

**Synchronous**: Request → Wait → Response (blocking)
**Asynchronous**: Request → Continue → Response later (non-blocking)

### Why Message Broker?

- Decouple services
- Handle traffic spikes
- Reliability (message persistence)
- Scalability

### Types

#### Message Queue
- **Pattern**: Producer → Queue → Consumer
- **Characteristics**: One consumer per message, message deleted after consumption
- **Use Cases**: Task processing, job queues
- **Examples**: RabbitMQ, SQS

#### Message Stream
- **Pattern**: Producer → Stream → Multiple Consumers
- **Characteristics**: Multiple consumers, messages retained
- **Use Cases**: Event streaming, log aggregation
- **Examples**: Kafka, Kinesis

### When to Use?

- Async processing needed
- Service decoupling
- Handling traffic spikes
- Event-driven architecture

## 🚀 Apache Kafka Deep Dive

### When to Use Kafka

- High throughput event streaming
- Real-time data pipelines
- Event sourcing
- Log aggregation

### Kafka Internals

**Concepts**:
- **Topic**: Stream of messages
- **Partition**: Topic divided into partitions
- **Producer**: Writes messages
- **Consumer**: Reads messages
- **Broker**: Kafka server
- **Consumer Group**: Multiple consumers processing partitions

**Key Features**:
- High throughput
- Durability (persistent storage)
- Scalability (horizontal)
- Fault tolerance (replication)

## 🔔 Real-time Pub/Sub

**Definition**: Publish-Subscribe pattern for real-time communication

**Use Cases**:
- Live notifications
- Chat applications
- Real-time dashboards
- Live updates

**Technologies**: WebSockets, Server-Sent Events (SSE), MQTT

## 🎭 Event-Driven Architecture

### Introduction to EDA

**Definition**: Architecture where services communicate via events

### Why Use EDA?

- Loose coupling
- Scalability
- Flexibility
- Real-time processing

### Patterns

#### Simple Event Notification
- Service publishes event
- Other services subscribe and react
- Fire-and-forget

#### Event-Carried State Transfer
- Events contain state data
- Services maintain local copies
- Eventual consistency

## 🌍 Distributed Systems

**Definition**: System where components are on different networked computers

**Characteristics**:
- Multiple nodes
- Network communication
- Concurrency
- No global clock
- Independent failures

**Challenges**:
- Network partitions
- Consistency
- Coordination
- Failure handling

## 👑 Leader Election

**Problem**: Need single leader in distributed system

**Solution**: Leader election algorithms
- Raft
- Paxos
- ZooKeeper

**Use Cases**:
- Master selection
- Coordination
- Exclusive resource access

## 📊 Big Data Tools

**For Large-Scale Processing**:
- **Hadoop**: Distributed storage and processing
- **Spark**: Fast data processing
- **Flink**: Stream processing
- **Elasticsearch**: Search and analytics

## 🔒 Consistency Deep Dive

### Strong Consistency

**Definition**: All nodes see same data immediately after write

**When to Choose**:
- Financial transactions
- Critical data
- Real-time systems

**Ways to Achieve**:
- Synchronous replication
- Two-phase commit
- Quorum-based reads/writes

### Eventual Consistency

**Definition**: Nodes will eventually have same data (may be temporarily inconsistent)

**When to Choose**:
- High availability needed
- Stale data acceptable
- Social media, content delivery

**Ways to Achieve**:
- Asynchronous replication
- Conflict resolution
- Vector clocks

## 🎯 Consistent Hashing

**Problem**: How to distribute data across nodes when nodes added/removed?

**Solution**: Consistent Hashing
- Hash both data and nodes to same space
- Data assigned to nearest node
- Minimal data movement on node changes

**Benefits**:
- Efficient rebalancing
- Load distribution
- Scalability

## 💾 Data Redundancy and Recovery

### Why Redundancy?

- Fault tolerance
- Data durability
- Disaster recovery

### Backup Methods

1. **Full Backup**: Complete copy
2. **Incremental Backup**: Only changes since last backup
3. **Continuous Replication**: Real-time copying

## 🔀 Proxy

### What is Proxy?

Server acting as intermediary between client and server

### Types

#### Forward Proxy
- Client → Proxy → Internet
- Hides client identity
- Use case: Corporate networks, VPNs

#### Reverse Proxy
- Client → Proxy → Backend Servers
- Hides server identity
- Use cases: Load balancing, SSL termination, caching

### Building Reverse Proxy

**Features**:
- Request routing
- Load distribution
- Health checks
- SSL termination

## ✅ How to Solve Any System Design Problem

### Step-by-Step Approach

1. **Clarify Requirements**
   - Functional requirements
   - Non-functional requirements
   - Scale (users, data, QPS)

2. **Estimate Scale**
   - Back-of-envelope calculations
   - Storage, bandwidth, servers

3. **Design High-Level Architecture**
   - Core components
   - Data flow
   - API design

4. **Deep Dive into Components**
   - Database design
   - Caching strategy
   - Load balancing
   - Message queues

5. **Address Scalability**
   - Horizontal scaling
   - Database sharding
   - CDN
   - Caching layers

6. **Handle Failures**
   - Redundancy
   - Failover
   - Monitoring
   - Disaster recovery

7. **Discuss Trade-offs**
   - Consistency vs Availability
   - Latency vs Throughput
   - Cost vs Performance

---

**Remember**: System design is iterative. Start simple, then optimize based on requirements!

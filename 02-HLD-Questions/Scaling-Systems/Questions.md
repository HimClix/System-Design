# Scaling Systems - HLD Questions

These questions focus on designing systems that can handle millions of users and scale horizontally.

## 1. Design a URL Shortener (like bit.ly)

### Problem Statement
Design a URL shortening service that converts long URLs into short, shareable links. The system should handle high traffic and support features like custom aliases, analytics, and expiration.

### Why This Question?
- **Frequency**: Extremely common. Tests understanding of hashing, distributed systems, and scalability.
- **Relevance**: URL shorteners are simple conceptually but require careful design for scale. Demonstrates key system design principles.
- **Interview Value**: Can extend with features like click analytics, custom domains, QR codes, link previews.

### Requirements

**Functional:**
- Shorten long URLs to short links
- Redirect short links to original URLs
- Support custom aliases (optional)
- Link expiration (optional)
- Click analytics

**Non-Functional:**
- High availability (99.9%)
- Low latency (< 100ms for redirect)
- Scalable to billions of URLs
- Handle 100M+ redirects per day

### Scale Estimation

- **Write QPS**: 1,000 URLs/second (86M per day)
- **Read QPS**: 100,000 redirects/second (8.6B per day)
- **Storage**: 100 bytes per URL × 1B URLs = 100GB (growing)
- **Read/Write Ratio**: 100:1 (read-heavy)

### High-Level Design

```
Client → Load Balancer → API Servers → Database
                              ↓
                         Cache (Redis)
                              ↓
                         Analytics DB
```

**Components:**
1. **API Service**: Handles shortening and redirect requests
2. **Database**: Stores URL mappings (short → long)
3. **Cache**: Hot URLs for fast redirects
4. **Hash Service**: Generates short codes
5. **Analytics Service**: Tracks clicks and metrics

### Detailed Design

**1. URL Shortening:**
- Generate unique short code (base62 encoding of counter or hash)
- Store mapping: short_code → long_url, created_at, expires_at
- Return short URL: https://short.ly/{code}

**2. URL Redirection:**
- Check cache first (Redis)
- If miss, query database
- Update cache for future requests
- Return 301/302 redirect

**3. Short Code Generation:**
- **Option A**: Counter-based (sequential, predictable)
- **Option B**: Hash-based (MD5/SHA, handle collisions)
- **Option C**: Random string (check uniqueness)

**4. Database Design:**
- **Table**: url_mappings
  - short_code (PK, indexed)
  - long_url
  - created_at
  - expires_at
  - click_count

**5. Caching Strategy:**
- Cache popular URLs (80-20 rule)
- TTL: 24 hours
- LRU eviction policy

### Scalability

**Database Scaling:**
- Sharding by short_code (consistent hashing)
- Read replicas for redirects
- Separate write and read databases

**Caching:**
- Distributed cache (Redis cluster)
- Cache-aside pattern
- Pre-warm cache with popular URLs

**CDN:**
- Cache redirects at edge (very high hit rate)
- Reduce latency globally

**Load Balancing:**
- Round-robin or least connections
- Health checks for API servers

### Trade-offs

- **Hash vs Counter**: Hash is distributed but has collision risk. Counter is simpler but requires coordination.
- **301 vs 302**: 301 (permanent) better for SEO, 302 (temporary) allows analytics.
- **Database vs Cache**: Database for persistence, cache for performance.

---

## 2. Design a Distributed Cache (like Redis)

### Problem Statement
Design a distributed caching system that can store key-value pairs, support TTL, and scale to handle millions of requests per second across multiple servers.

### Why This Question?
- **Frequency**: Common. Tests understanding of distributed systems, consistency, and caching strategies.
- **Relevance**: Caching is fundamental to scalable systems. Understanding cache design is crucial.
- **Interview Value**: Can extend with features like pub-sub, persistence, clustering, replication.

### Requirements

**Functional:**
- Get, Set, Delete operations
- TTL (Time To Live) support
- Eviction policies (LRU, LFU, TTL-based)
- Atomic operations

**Non-Functional:**
- Low latency (< 1ms)
- High throughput (1M+ ops/sec)
- High availability
- Memory efficient

### Scale Estimation

- **QPS**: 1M+ operations/second
- **Data Size**: 100GB - 1TB in memory
- **Keys**: Billions of keys
- **TTL**: Most keys expire within 24 hours

### High-Level Design

```
Client → Load Balancer → Cache Servers (Sharded)
                              ↓
                         Replication (Master-Slave)
                              ↓
                         Persistence (Optional)
```

**Components:**
1. **Cache Nodes**: Store key-value pairs in memory
2. **Sharding**: Distribute keys across nodes
3. **Replication**: Master-slave for availability
4. **Eviction**: Remove expired/least-used keys
5. **Persistence**: Optional disk backup

### Detailed Design

**1. Sharding:**
- Consistent hashing for key distribution
- Virtual nodes for better load distribution
- Rehashing on node addition/removal

**2. Data Structure:**
- Hash table for O(1) lookup
- Linked list for LRU eviction
- Heap for TTL-based eviction

**3. Eviction Policies:**
- **LRU**: Least Recently Used
- **LFU**: Least Frequently Used
- **TTL**: Remove expired keys
- **Random**: Random eviction

**4. Replication:**
- Master-slave replication
- Async replication for performance
- Read from slave, write to master

**5. Consistency:**
- Eventual consistency (read from any replica)
- Strong consistency option (read from master)

### Scalability

**Horizontal Scaling:**
- Add more cache nodes
- Rebalance keys using consistent hashing
- No downtime with virtual nodes

**Performance:**
- In-memory storage for speed
- Network optimization (connection pooling)
- Batch operations

**Availability:**
- Replication for fault tolerance
- Automatic failover
- Health checks and monitoring

### Trade-offs

- **Consistency vs Availability**: Choose based on use case
- **Memory vs Persistence**: Memory for speed, disk for durability
- **Synchronous vs Async Replication**: Sync for consistency, async for performance

---

## 3. Design a Web Crawler

### Problem Statement
Design a web crawler that can crawl billions of web pages, respect robots.txt, handle different content types, and avoid duplicate crawling.

### Why This Question?
- **Frequency**: Common. Tests understanding of distributed systems, queue management, and deduplication.
- **Relevance**: Web crawlers are fundamental to search engines. Demonstrates complex distributed coordination.
- **Interview Value**: Can extend with features like priority crawling, content extraction, indexing.

### Requirements

**Functional:**
- Crawl web pages starting from seed URLs
- Respect robots.txt and rate limits
- Handle different content types (HTML, PDF, images)
- Avoid duplicate URLs
- Extract and store content

**Non-Functional:**
- Crawl 1B+ pages
- Handle 10K+ pages/second
- Respect politeness (delay between requests to same domain)
- Handle failures gracefully

### Scale Estimation

- **Pages to Crawl**: 1B+ pages
- **Crawl Rate**: 10K pages/second
- **Storage**: 100KB per page = 100TB
- **URLs**: Billions of unique URLs

### High-Level Design

```
Seed URLs → URL Frontier → Crawler Workers → Content Parser
                ↓                              ↓
          URL Deduplication              Content Storage
                ↓
          Robots.txt Cache
```

**Components:**
1. **URL Frontier**: Queue of URLs to crawl (priority queue)
2. **Crawler Workers**: Fetch pages from internet
3. **URL Deduplication**: Bloom filter + database
4. **Content Parser**: Extract links and content
5. **Robots.txt Cache**: Store and respect robots.txt
6. **Content Storage**: Store crawled content

### Detailed Design

**1. URL Frontier:**
- Priority queue (important URLs first)
- Separate queues per domain (politeness)
- Rate limiting per domain

**2. URL Deduplication:**
- Bloom filter for fast duplicate check
- Database for confirmed unique URLs
- Handle false positives from Bloom filter

**3. Robots.txt:**
- Cache robots.txt per domain
- Parse and respect crawl-delay
- Check disallowed paths before crawling

**4. Content Parsing:**
- Extract links from HTML
- Normalize URLs (remove fragments, handle relative URLs)
- Extract text content
- Handle different content types

**5. Politeness:**
- Delay between requests to same domain
- Respect robots.txt crawl-delay
- Distributed rate limiting

### Scalability

**Distributed Crawling:**
- Multiple crawler workers
- Distributed URL frontier (partitioned by domain)
- Shared deduplication service

**Storage:**
- Distributed storage (HDFS, S3)
- Compression for content
- Indexing for fast retrieval

**Deduplication:**
- Distributed Bloom filters
- Sharded database for URL storage
- Periodic cleanup of old URLs

### Trade-offs

- **Breadth-first vs Depth-first**: Breadth for discovery, depth for specific sites
- **Freshness vs Coverage**: Balance recrawling vs new pages
- **Politeness vs Speed**: Respect rate limits vs fast crawling

---

## 4. Design a Notification System

### Problem Statement
Design a notification system that can send millions of notifications (Email, SMS, Push) per day to users. Support different notification types, priorities, and delivery channels.

### Why This Question?
- **Frequency**: Very common. Tests understanding of message queues, worker pools, and multi-channel delivery.
- **Relevance**: Notification systems are critical in modern applications. Demonstrates async processing and reliability.
- **Interview Value**: Can extend with features like delivery tracking, retry logic, user preferences, batching.

### Requirements

**Functional:**
- Send notifications via Email, SMS, Push
- Support different notification types (transactional, marketing)
- User preferences (opt-in/opt-out)
- Delivery status tracking

**Non-Functional:**
- Handle 10M+ notifications/day
- Low latency (< 5 seconds)
- High reliability (99.9% delivery)
- Support priority queues

### Scale Estimation

- **Notifications**: 10M per day (~115 per second)
- **Peak Load**: 10x average = 1,150 per second
- **Channels**: 60% Email, 30% Push, 10% SMS
- **Storage**: Delivery logs, user preferences

### High-Level Design

```
API → Message Queue → Worker Pool → Channel Handlers
                              ↓
                         Delivery Tracking
                              ↓
                         User Preferences DB
```

**Components:**
1. **API Service**: Accept notification requests
2. **Message Queue**: Buffer notifications (RabbitMQ, Kafka)
3. **Worker Pool**: Process notifications
4. **Channel Handlers**: Email, SMS, Push services
5. **Delivery Tracking**: Log delivery status
6. **User Preferences**: Store opt-in/opt-out

### Detailed Design

**1. Notification Request:**
- Validate request
- Check user preferences
- Enqueue to appropriate queue (by priority/channel)

**2. Message Queue:**
- Separate queues by priority (high, normal, low)
- Separate queues by channel (email, sms, push)
- Dead letter queue for failures

**3. Worker Pool:**
- Multiple workers per channel
- Auto-scaling based on queue depth
- Handle rate limits per channel

**4. Channel Handlers:**
- **Email**: SMTP service (SendGrid, SES)
- **SMS**: SMS gateway (Twilio, AWS SNS)
- **Push**: APNS (iOS), FCM (Android)

**5. Delivery Tracking:**
- Log all delivery attempts
- Track status: queued, sent, delivered, failed
- Support webhooks for delivery confirmation

**6. Retry Logic:**
- Exponential backoff
- Max retry attempts (3-5)
- Move to DLQ after max retries

### Scalability

**Horizontal Scaling:**
- Add more workers
- Partition queues by user_id or channel
- Distributed message queue (Kafka)

**Performance:**
- Batch processing for efficiency
- Connection pooling for external services
- Async processing (non-blocking)

**Reliability:**
- Message persistence
- Idempotency (prevent duplicate sends)
- Circuit breakers for external services

### Trade-offs

- **Synchronous vs Async**: Async for scale, sync for immediate delivery
- **At-least-once vs Exactly-once**: Choose based on use case
- **Priority vs Fairness**: High priority vs fair distribution

---

## 5. Design a Rate Limiter (Distributed)

### Problem Statement
Design a distributed rate limiter that can limit API requests per user/IP across multiple servers. Support different rate limiting strategies (sliding window, token bucket).

### Why This Question?
- **Frequency**: Common. Tests understanding of distributed coordination and time-based algorithms.
- **Relevance**: Rate limiting is essential for API protection. Distributed rate limiting is challenging.
- **Interview Value**: Can extend with features like different limits per endpoint, user tiers, dynamic limits.

### Requirements

**Functional:**
- Limit requests per user/IP/endpoint
- Support multiple strategies (sliding window, token bucket)
- Return rate limit headers
- Support different time windows

**Non-Functional:**
- Low latency (< 5ms overhead)
- Handle 1M+ requests/second
- Consistent across servers
- Memory efficient

### Scale Estimation

- **QPS**: 1M+ requests/second
- **Users**: 100M+ users
- **Storage**: Rate limit counters (Redis)
- **Memory**: ~100 bytes per user limit = 10GB

### High-Level Design

```
API Request → Rate Limiter → Redis (Counters) → Allow/Deny
                                      ↓
                              Sliding Window / Token Bucket
```

**Components:**
1. **Rate Limiter Service**: Check and update limits
2. **Redis Cluster**: Store counters and timestamps
3. **Strategy Implementations**: Sliding window, token bucket
4. **Configuration Service**: Rate limit rules

### Detailed Design

**1. Sliding Window:**
- Store request timestamps in sorted set
- Count requests in current window
- Remove old timestamps outside window
- Redis: ZADD, ZREMRANGEBYSCORE, ZCARD

**2. Token Bucket:**
- Maintain bucket with tokens
- Refill tokens at fixed rate
- Allow request if tokens available
- Redis: INCR with TTL, or Lua script

**3. Distributed Coordination:**
- Redis for shared state
- Lua scripts for atomic operations
- Consistent hashing for key distribution

**4. Rate Limit Headers:**
- X-RateLimit-Limit
- X-RateLimit-Remaining
- X-RateLimit-Reset

**5. Configuration:**
- Per-user limits
- Per-endpoint limits
- Per-IP limits
- Tiered limits (free, premium)

### Scalability

**Redis Scaling:**
- Redis cluster for sharding
- Replication for availability
- Memory optimization (compression)

**Performance:**
- Lua scripts for atomicity
- Pipeline requests to Redis
- Local cache for frequently checked limits

**Consistency:**
- Redis provides strong consistency
- Handle Redis failures (fail open or closed)

### Trade-offs

- **Precision vs Performance**: More precise = more Redis calls
- **Memory vs Accuracy**: Trade-off in sliding window implementation
- **Fail Open vs Fail Closed**: Allow or deny on Redis failure

---

## 6. Design a Log Ingestion System for Microservices

### Problem Statement
Design a system to collect, process, and store logs from various microservices. The system should handle high-throughput log data, support real-time processing, and ensure reliability.

### Why This Question?
- **Frequency**: Common for backend roles. Tests understanding of data ingestion, streaming, and observability.
- **Relevance**: Logging is critical for debugging and monitoring microservices. Demonstrates handling high-volume, time-series data.
- **Interview Value**: Can extend with features like log aggregation, alerting, log retention policies, and search.

### Requirements

**Functional:**
- Ingest logs from multiple microservices
- Parse and structure log data
- Store logs for querying
- Support log search and filtering
- Real-time log streaming

**Non-Functional:**
- Handle millions of log entries per second
- Low latency for log ingestion (< 100ms)
- High availability (99.9%)
- Scalable to thousands of microservices
- Support log retention policies

### Scale Estimation

- **Log Volume**: 1M log entries/second
- **Microservices**: 1,000+ services
- **Log Size**: Average 1KB per log entry
- **Storage**: 1KB × 1M/sec × 86400 = 86GB/day
- **Retention**: 30 days = 2.5TB

### High-Level Design

```
Microservices → Log Agents → Message Queue → Log Processors → Storage
                                      ↓
                                 Real-time Stream
                                      ↓
                                 Search Index
```

**Components:**
1. **Log Agents**: Collect logs from microservices
2. **Message Queue**: Buffer logs (Kafka, Kinesis)
3. **Log Processors**: Parse, enrich, and route logs
4. **Storage**: Time-series database (Elasticsearch, InfluxDB)
5. **Search Index**: Enable fast log search
6. **Real-time Stream**: Stream logs for monitoring

### Detailed Design

**1. Log Collection:**
- Log agents on each microservice
- Push or pull model
- Structured logging (JSON format)
- Include metadata (service, timestamp, level)

**2. Message Queue:**
- Kafka or Kinesis for high throughput
- Partition by service or time
- Retention based on policy
- Handle backpressure

**3. Log Processing:**
- Parse log formats
- Enrich with metadata (host, region, environment)
- Route to appropriate storage
- Filter and transform logs

**4. Storage:**
- Time-series database for structured queries
- Object storage for raw logs (S3)
- Index for fast search (Elasticsearch)
- Tiered storage (hot, warm, cold)

**5. Search and Query:**
- Full-text search on logs
- Filter by service, time range, log level
- Aggregation queries
- Real-time dashboards

**6. Retention:**
- Hot storage: Recent logs (7 days)
- Warm storage: Older logs (30 days)
- Cold storage: Archived logs (1 year+)
- Automatic deletion based on policy

### Scalability

**Horizontal Scaling:**
- Add more log processors
- Scale message queue partitions
- Distributed storage cluster
- Load balance log agents

**Performance:**
- Batch processing for efficiency
- Compression for storage
- Caching for frequent queries
- Parallel processing

**Reliability:**
- Message queue replication
- Storage replication
- Failover mechanisms
- Monitoring and alerting

### Trade-offs

- **Push vs Pull**: Push for real-time, pull for reliability
- **Storage Format**: Structured vs unstructured (structured easier to query)
- **Retention**: Longer retention = more storage cost
- **Real-time vs Batch**: Real-time for alerts, batch for analytics

---

## 7. Design a Review and Rating System

### Problem Statement
Design a system that allows users to review and rate products/services. The system should handle large-scale data, aggregate ratings, and support filtering and sorting.

### Why This Question?
- **Frequency**: Common for e-commerce and service platforms. Tests understanding of aggregation and data consistency.
- **Relevance**: Reviews are critical for user trust. Demonstrates handling user-generated content at scale.
- **Interview Value**: Can extend with features like review moderation, helpful votes, photo reviews, and sentiment analysis.

### Requirements

**Functional:**
- Users can write reviews
- Users can rate (1-5 stars)
- View reviews for a product
- Aggregate ratings (average, count)
- Filter and sort reviews
- Report inappropriate reviews

**Non-Functional:**
- Handle millions of reviews
- Low latency for reading (< 50ms)
- High availability (99.9%)
- Support real-time rating updates
- Handle spam and fraud

### Scale Estimation

- **Reviews**: 100M reviews
- **Products**: 10M products
- **Write QPS**: 1,000 reviews/second
- **Read QPS**: 100,000 reads/second
- **Storage**: 500 bytes per review = 50GB

### High-Level Design

```
Users → API Gateway → Review Service → Database
                            ↓
                       Rating Aggregation
                            ↓
                       Cache (Redis)
                            ↓
                       Search Index
```

**Components:**
1. **Review Service**: Handles review CRUD operations
2. **Rating Aggregation**: Calculate average ratings
3. **Database**: Store reviews and ratings
4. **Cache**: Cache aggregated ratings
5. **Search Index**: Enable review search
6. **Moderation Service**: Filter spam/fraud

### Detailed Design

**1. Data Model:**
- **Reviews Table**: review_id, product_id, user_id, rating, text, timestamp
- **Ratings Table**: product_id, total_ratings, sum_ratings, average_rating
- **Indexes**: product_id, user_id, timestamp

**2. Write Path:**
- Validate review (length, content)
- Check for duplicate reviews
- Store review in database
- Update rating aggregation
- Invalidate cache
- Trigger moderation (async)

**3. Read Path:**
- Check cache for aggregated rating
- Query reviews with filters
- Sort by relevance, date, rating
- Paginate results
- Return reviews and aggregated rating

**4. Rating Aggregation:**
- Pre-compute average ratings
- Update on every new review
- Use materialized view or background job
- Cache aggregated values

**5. Filtering and Sorting:**
- Filter by rating (1-5 stars)
- Sort by date, helpfulness, rating
- Full-text search on review text
- Filter by verified purchase

**6. Spam Prevention:**
- Rate limiting per user
- Duplicate detection
- Content moderation (ML-based)
- User reputation system

### Scalability

**Database Scaling:**
- Shard by product_id
- Read replicas for reads
- Separate aggregation database
- Partition reviews table by date

**Caching:**
- Cache aggregated ratings (high hit rate)
- Cache popular product reviews
- CDN for static review content
- Cache invalidation strategy

**Performance:**
- Pre-compute aggregations
- Batch updates for ratings
- Async moderation processing
- Optimize queries with indexes

### Trade-offs

- **Consistency vs Availability**: Eventual consistency for ratings (AP)
- **Real-time vs Batch**: Real-time for user experience, batch for cost
- **Storage**: Store all reviews vs archive old reviews
- **Moderation**: Real-time vs async (async for scale)

---

## 📝 Practice Tips

1. **Start with Requirements**: Always clarify scale and features
2. **Estimate First**: Calculate QPS, storage, bandwidth
3. **Design Core First**: Get basic design right before optimization
4. **Think Scalability**: How does it scale to 10x, 100x?
5. **Discuss Trade-offs**: Every decision has pros and cons
6. **Draw Diagrams**: Visual representation helps communication

---

## 🔗 Related Resources

- [Distributed Systems](../Distributed-Systems/Questions.md)
- [Storage Systems](../Storage-Systems/Questions.md)
- [HLD Fundamentals](../../04-Study-Roadmap/HLD-Fundamentals.md)

# Amazon - High-Level Design Questions

Amazon-specific HLD questions focused on e-commerce scale and AWS infrastructure.

## Common HLD Questions at Amazon

### 1. Design Amazon (E-commerce Platform)

**Problem Statement**: Design an e-commerce platform that handles product catalog, shopping cart, orders, payments, and recommendations for millions of users.

**Why This Question?**
- **Core Business**: E-commerce is Amazon's main business
- **Massive Scale**: Millions of products, billions of orders
- **Complexity**: Multiple services, integrations

**Requirements**:
- Product catalog and search
- Shopping cart and checkout
- Order management
- Payment processing
- Recommendations
- Handle millions of users

**Scale Estimation**:
- **Users**: 300M+ active users
- **Products**: 12M+ products
- **Orders**: Millions per day
- **QPS**: 100K+ requests/second
- **Storage**: Petabytes of data

**High-Level Design**:
```
Users → API Gateway → Services → Databases
              ↓
        Product Service
              ↓
        Cart Service
              ↓
        Order Service
              ↓
        Payment Service
              ↓
        Recommendation Service
```

**Key Components**:
1. **Product Service**: Catalog, search
2. **Cart Service**: Shopping cart
3. **Order Service**: Order management
4. **Payment Service**: Payment processing
5. **Inventory Service**: Stock management
6. **Recommendation Service**: Product recommendations

**Detailed Design**:
- **Catalog**: Product database, search index
- **Cart**: Redis cache, database persistence
- **Orders**: Distributed database, event-driven
- **Payments**: Payment gateway integration
- **Inventory**: Real-time stock tracking
- **Recommendations**: ML-based recommendations

**Trade-offs**:
- **Consistency**: Strong for orders, eventual for recommendations
- **Caching**: Cache products vs freshness
- **Inventory**: Optimistic vs pessimistic locking

---

### 2. Design Amazon Prime Video

**Problem Statement**: Design a video streaming service that delivers content globally with recommendations and multiple device support.

**Why This Question?**
- **Amazon Product**: Prime Video is growing
- **Streaming**: Video delivery at scale
- **Recommendations**: Content recommendations

**Requirements**:
- Video upload and processing
- Global content delivery
- Recommendations
- Multiple device support
- Handle millions of viewers

**Scale Estimation**:
- **Users**: 200M+ Prime members
- **Content**: Thousands of titles
- **Viewers**: Millions concurrent
- **Bandwidth**: Petabytes/day
- **Storage**: Exabytes of video

**High-Level Design**:
```
Upload → Processing → Storage → CDN → Streaming
            ↓
      Recommendation Engine
            ↓
      User Preferences
```

**Key Components**:
1. **Upload Service**: Video ingestion
2. **Processing Service**: Transcoding, thumbnails
3. **Storage**: Object storage (S3)
4. **CDN**: CloudFront for delivery
5. **Streaming Service**: Adaptive bitrate streaming
6. **Recommendation Service**: Content recommendations

**Detailed Design**:
- **Upload**: Chunked upload, resumable
- **Processing**: Multiple formats, qualities
- **Storage**: S3, tiered storage
- **CDN**: CloudFront, edge caching
- **Streaming**: HLS, DASH protocols
- **Recommendations**: Collaborative filtering, ML

**Trade-offs**:
- **Quality vs Bandwidth**: Higher quality vs more bandwidth
- **CDN vs Cost**: More edge locations vs cost
- **Recommendations**: Accuracy vs latency

---

### 3. Design AWS S3 (Object Storage)

**Problem Statement**: Design a distributed object storage system that can store exabytes of data with high durability and availability.

**Why This Question?**
- **AWS Core Service**: S3 is fundamental AWS service
- **Scale**: Exabytes of data
- **Durability**: 11 9's durability requirement

**Requirements**:
- Store and retrieve objects
- High durability (99.999999999%)
- High availability (99.99%)
- Support billions of objects
- Handle millions of requests/second

**Scale Estimation**:
- **Objects**: 100+ trillion objects
- **Storage**: Exabytes
- **Requests**: Millions/second
- **Durability**: 11 9's
- **Availability**: 99.99%

**High-Level Design**:
```
Client → API Gateway → Metadata Service → Storage Nodes
                            ↓
                      Erasure Coding
                            ↓
                      Replication
```

**Key Components**:
1. **API Service**: PUT, GET, DELETE operations
2. **Metadata Service**: Object metadata
3. **Storage Nodes**: Object data storage
4. **Erasure Coding**: Data durability
5. **Replication**: Geographic replication

**Detailed Design**:
- **Storage**: Erasure coding (10+4), replication
- **Metadata**: Separate metadata service
- **Durability**: Multiple copies, erasure coding
- **Availability**: Multi-AZ, automatic failover
- **Performance**: Parallel reads, caching

**Trade-offs**:
- **Durability vs Cost**: More redundancy vs cost
- **Consistency**: Strong vs eventual
- **Storage**: More formats vs complexity

---

### 4. Design a URL Shortening service like TinyURL

**Problem Statement**: Design a URL shortening service that converts long URLs into short, shareable links.

**Why This Question?**
- **Amazon Question**: Frequently asked
- **Common Problem**: Many companies ask this
- **Scale**: Must handle billions of URLs

**Requirements**:
- Shorten long URLs
- Redirect short URLs to long URLs
- Handle billions of URLs
- High availability

**Scale Estimation**:
- **URLs**: Billions of URLs
- **Requests**: Millions per second
- **Storage**: Terabytes
- **Read/Write Ratio**: 100:1

**High-Level Design**:
```
User → Shorten API → Hash Service → Storage → Short URL
```

**Key Components**:
1. **Shorten Service**: Generate short URLs
2. **Hash Service**: URL hashing
3. **Storage**: Key-value store
4. **Redirect Service**: Redirect short URLs

**Detailed Design**:
- **Encoding**: Base62 encoding
- **Storage**: DynamoDB, sharding
- **Caching**: ElastiCache
- **CDN**: CloudFront for redirects

**Trade-offs**:
- **Encoding**: Shorter URLs vs collision risk
- **Storage**: DynamoDB vs S3
- **Cache**: More cache vs cost

---

### 5. Design a Distributed Metrics Logging and Aggregation System

**Problem Statement**: Design a system that collects, aggregates, and stores metrics from thousands of servers.

**Why This Question?**
- **Amazon Question**: AWS CloudWatch needs this
- **Very Hard**: Complex distributed system
- **Scale**: Billions of metrics

**Requirements**:
- Collect metrics from thousands of servers
- Real-time aggregation
- Store time-series data
- Support queries and dashboards

**Scale Estimation**:
- **Servers**: Thousands
- **Metrics**: Millions per second
- **Data Points**: Billions per day
- **Storage**: Petabytes

**High-Level Design**:
```
Servers → CloudWatch Agents → Kinesis → Lambda → S3/DynamoDB
```

**Key Components**:
1. **Agents**: CloudWatch agents
2. **Kinesis**: Stream processing
3. **Lambda**: Aggregation functions
4. **S3/DynamoDB**: Storage
5. **CloudWatch**: Query and dashboard

**Detailed Design**:
- **Collection**: CloudWatch agents
- **Streaming**: Kinesis streams
- **Aggregation**: Lambda functions
- **Storage**: S3, DynamoDB
- **Query**: CloudWatch queries

**Trade-offs**:
- **Resolution**: Higher resolution vs storage
- **Latency**: Lower latency vs cost
- **Storage**: More retention vs cost

---

## 📝 Amazon Interview Tips

1. **E-commerce Domain**: Deep understanding of e-commerce
2. **AWS Services**: Knowledge of AWS helps
3. **Scale**: Always think about massive scale
4. **Reliability**: High availability critical
5. **Business Logic**: Complex business rules

---

## 🔗 Related Resources

- [Amazon LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [E-commerce Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#1-design-an-e-commerce-platform-core-components)
- [
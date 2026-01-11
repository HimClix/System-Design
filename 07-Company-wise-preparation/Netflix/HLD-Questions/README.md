# Netflix - High-Level Design Questions

Netflix-specific HLD questions focused on video streaming at massive scale.

## Common HLD Questions at Netflix

### 1. Design Netflix (Video Streaming Service)

**Problem Statement**: Design a video streaming platform that delivers content globally to millions of concurrent viewers with recommendations and multiple device support.

**Why This Question?**
- **Core Business**: Streaming is Netflix's main business
- **Massive Scale**: 200M+ subscribers, billions of hours watched
- **Complexity**: CDN, transcoding, recommendations

**Requirements**:
- Video upload and processing
- Global content delivery
- Recommendations
- Multiple device support
- Handle 200M+ subscribers

**Scale Estimation**:
- **Subscribers**: 200M+ worldwide
- **Concurrent Viewers**: Millions
- **Content**: Thousands of titles
- **Bandwidth**: Petabytes/day
- **Storage**: Exabytes of video

**High-Level Design**:
```
Upload → Processing → Storage → CDN → Streaming
            ↓
      Recommendation Engine
            ↓
      User Service
```

**Key Components**:
1. **Upload Service**: Video ingestion
2. **Processing Service**: Transcoding, thumbnails
3. **Storage**: Object storage for videos
4. **CDN**: Global content delivery
5. **Streaming Service**: Adaptive bitrate streaming
6. **Recommendation Service**: ML-based recommendations

**Detailed Design**:
- **Upload**: Chunked upload, resumable
- **Processing**: Multiple formats (H.264, VP9, AV1)
- **Storage**: S3-like storage, tiered
- **CDN**: Open Connect (Netflix CDN), edge caching
- **Streaming**: Adaptive bitrate (ABR), HLS/DASH
- **Recommendations**: Collaborative filtering, ML models

**Trade-offs**:
- **Quality vs Bandwidth**: Higher quality vs more bandwidth
- **CDN vs Cost**: More edge locations vs cost
- **Recommendations**: Accuracy vs latency
- **Storage**: More formats vs storage cost

---

### 2. Design Netflix Content Delivery Network (Open Connect)

**Problem Statement**: Design a CDN specifically optimized for video delivery with edge servers and intelligent caching.

**Why This Question?**
- **Netflix Infrastructure**: Open Connect is Netflix's CDN
- **Optimization**: Video-specific optimizations
- **Scale**: Global delivery

**Requirements**:
- Cache popular content at edge
- Minimize latency
- Handle peak traffic
- Optimize for video streaming

**Scale Estimation**:
- **Edge Servers**: Thousands globally
- **Cache Capacity**: Petabytes
- **Traffic**: Petabytes/day
- **Peak Traffic**: Millions of concurrent streams

**High-Level Design**:
```
Origin → Edge Servers → Users
            ↓
      Cache Management
            ↓
      Traffic Routing
```

**Key Components**:
1. **Edge Servers**: Cache servers at edge
2. **Cache Management**: What to cache, eviction
3. **Traffic Routing**: Route to nearest edge
4. **Origin Servers**: Source of content
5. **Analytics**: Cache hit rates, performance

**Detailed Design**:
- **Caching**: Cache popular content, predictive caching
- **Routing**: DNS-based routing, anycast
- **Eviction**: LRU, popularity-based
- **Prefetching**: Predict and pre-cache
- **Optimization**: Video-specific optimizations

**Trade-offs**:
- **Cache Size**: More cache vs cost
- **Freshness**: Stale content vs updates
- **Locations**: More locations vs cost

---

### 3. Netflix: Limit the Number of Screens Each User Can Watch

**Problem Statement**: Design a system that limits the number of simultaneous screens a user can watch Netflix on based on their subscription plan.

**Why This Question?**
- **Netflix Question**: Core feature for subscription management
- **Hard**: Concurrency and state management
- **Real-Time**: Real-time screen limit enforcement

**Requirements**:
- Enforce screen limits per subscription
- Track active screens per user
- Handle screen start/stop events
- Real-time enforcement

**Scale Estimation**:
- **Users**: 200M+ subscribers
- **Active Streams**: Millions concurrent
- **Events**: Millions per second
- **Latency**: < 100ms

**High-Level Design**:
```
User Starts Stream → Stream Service → Limit Checker → Stream Registry
                                            ↓
                                      Subscription Service
                                            ↓
                                      Enforcement Service
```

**Key Components**:
1. **Stream Service**: Stream management
2. **Limit Checker**: Check screen limits
3. **Subscription Service**: Subscription plans
4. **Stream Registry**: Active streams tracking
5. **Enforcement Service**: Limit enforcement

**Detailed Design**:
- **Tracking**: Redis for active streams
- **Limits**: Per subscription tier
- **Enforcement**: Real-time checks
- **Events**: Stream start/stop events
- **Caching**: Cache subscription limits

**Trade-offs**:
- **Consistency**: Strong vs eventual consistency
- **Latency**: Lower latency vs more checks
- **Storage**: More tracking vs cost

---

### 4. Design a Control Plane for a Distributed Database

**Problem Statement**: Design a control plane that manages configuration, routing, and coordination for a distributed database.

**Why This Question?**
- **Netflix Question**: Netflix uses distributed databases
- **Very Hard**: Complex distributed system
- **Control Plane**: Critical for database operations

**Requirements**:
- Manage database configuration
- Route queries to correct shards
- Handle node failures
- Coordinate distributed operations

**Scale Estimation**:
- **Nodes**: Thousands of database nodes
- **Queries**: Millions per second
- **Config Updates**: Thousands per day
- **Latency**: < 10ms for routing

**High-Level Design**:
```
Queries → Control Plane → Router → Shard → Database Node
            ↓
      Config Service
            ↓
      Health Monitor
            ↓
      Coordinator Service
```

**Key Components**:
1. **Config Service**: Configuration management
2. **Router**: Query routing
3. **Health Monitor**: Node health monitoring
4. **Coordinator**: Distributed coordination
5. **Metadata Service**: Shard metadata

**Detailed Design**:
- **Configuration**: Centralized config, versioning
- **Routing**: Consistent hashing, load balancing
- **Health**: Health checks, automatic failover
- **Coordination**: Consensus protocol (Raft)
- **Metadata**: Shard locations, routing rules

**Trade-offs**:
- **Consistency**: Strong vs eventual consistency
- **Availability**: Higher availability vs consistency
- **Latency**: Lower latency vs more coordination

---

## 📝 Netflix Interview Tips

1. **Video Streaming**: CDN, adaptive bitrate
2. **Recommendations**: ML algorithms
3. **Scale**: Millions of concurrent streams
4. **Content Processing**: Transcoding, formats
5. **Global Delivery**: CDN, edge caching

---

## 🔗 Related Resources

- [Netflix LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Streaming Systems](../../../02-HLD-Questions/Scaling-Systems/Questions.md)
- [
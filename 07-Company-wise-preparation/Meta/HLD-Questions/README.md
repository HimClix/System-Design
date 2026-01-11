# Meta (Facebook) - High-Level Design Questions

Meta-specific HLD questions focused on social networking at massive scale.

## Common HLD Questions at Meta

### 1. Design Facebook (Social Network)

**Problem Statement**: Design a social networking platform supporting billions of users with features like profiles, friendships, posts, feed, and messaging.

**Why This Question?**
- **Core Product**: Facebook is Meta's main product
- **Massive Scale**: 3B+ users, billions of posts
- **Complexity**: Social graph, feed ranking, real-time updates

**Requirements**:
- User profiles and authentication
- Friend connections and social graph
- Post creation and sharing
- Personalized news feed
- Real-time messaging
- Handle billions of users

**Scale Estimation**:
- **Users**: 3B+ monthly active users
- **Posts**: Billions per day
- **Feed Requests**: Millions per second
- **Messages**: Billions per day
- **Storage**: Petabytes of data

**High-Level Design**:
```
Users → API Gateway → Services → Databases
              ↓
        Social Graph Service
              ↓
        Feed Generation Service
              ↓
        Ranking Service (ML)
              ↓
        Cache (Redis)
```

**Key Components**:
1. **User Service**: Profiles, authentication
2. **Social Graph Service**: Friends, connections
3. **Post Service**: Create, store posts
4. **Feed Service**: Generate personalized feeds
5. **Ranking Service**: ML-based feed ranking
6. **Messaging Service**: Real-time messaging

**Detailed Design**:
- **Social Graph**: Graph database (TAO), sharding
- **Feed Generation**: Fan-out (write-time or read-time)
- **Ranking**: ML models, real-time scoring
- **Caching**: Multi-level caching (CDN, Redis)
- **Messaging**: WebSockets, message queues

**Trade-offs**:
- **Fan-out Strategy**: Write-time (fast reads) vs Read-time (fresh content)
- **Ranking**: Relevance vs Performance
- **Consistency**: Strong vs Eventual (eventual for feed)

---

### 2. Design Instagram

**Problem Statement**: Design a photo/video sharing platform with feed, stories, and real-time interactions.

**Why This Question?**
- **Meta Product**: Instagram is part of Meta
- **Media**: Photo/video processing and storage
- **Scale**: 2B+ users, billions of photos

**Requirements**:
- Photo/video upload and processing
- Feed generation
- Stories (24-hour content)
- Real-time interactions
- Handle 2B+ users

**Scale Estimation**:
- **Users**: 2B+ monthly active users
- **Photos**: Millions uploaded/day
- **Feed Requests**: Millions/second
- **Storage**: Petabytes of media
- **Bandwidth**: Petabytes/day

**High-Level Design**:
```
Upload → Processing → Storage → CDN → Feed Service
            ↓
      Thumbnail Generation
            ↓
      Feed Ranking
```

**Key Components**:
1. **Upload Service**: Handle media uploads
2. **Processing Service**: Resize, transcode
3. **Storage**: Object storage for media
4. **CDN**: Global content delivery
5. **Feed Service**: Generate feeds
6. **Story Service**: Temporary content

**Detailed Design**:
- **Upload**: Chunked upload, resumable
- **Processing**: Multiple sizes, formats
- **Storage**: Object storage, replication
- **CDN**: Edge caching for media
- **Feed**: Fan-out on write
- **Stories**: TTL-based expiration

**Trade-offs**:
- **Media Quality**: Higher quality vs storage/bandwidth
- **Feed Freshness**: Real-time vs cached
- **Storage**: More formats vs cost

---

### 3. Design WhatsApp

**Problem Statement**: Design a messaging platform supporting billions of users with end-to-end encryption and real-time delivery.

**Why This Question?**
- **Meta Product**: WhatsApp is Meta's messaging app
- **Scale**: 2B+ users, billions of messages
- **Security**: End-to-end encryption

**Requirements**:
- One-on-one and group messaging
- End-to-end encryption
- Real-time delivery
- Media sharing
- Handle 2B+ users

**Scale Estimation**:
- **Users**: 2B+ monthly active users
- **Messages**: Billions per day
- **Concurrent Connections**: Millions
- **Storage**: Petabytes of messages

**High-Level Design**:
```
Client → Message Service → Encryption → Storage → Delivery
                ↓
          Group Service
                ↓
          Media Service
```

**Key Components**:
1. **Message Service**: Send/receive messages
2. **Encryption Service**: End-to-end encryption
3. **Group Service**: Group chat management
4. **Media Service**: Photo/video sharing
5. **Delivery Service**: Real-time message delivery

**Detailed Design**:
- **Messaging**: WebSocket connections
- **Encryption**: Signal protocol, key exchange
- **Storage**: Message persistence
- **Delivery**: Queue-based delivery
- **Groups**: Group management, permissions

**Trade-offs**:
- **Encryption**: Security vs Performance
- **Delivery**: At-least-once vs Exactly-once
- **Storage**: Message retention vs cost

---

### 4. Design Facebook Ads Platform

**Problem Statement**: Design an advertising platform that matches ads to users based on targeting criteria and handles real-time bidding.

**Why This Question?**
- **Revenue Source**: Ads are Meta's main revenue
- **Complexity**: Targeting, bidding, auction
- **Scale**: Millions of ads, billions of impressions

**Requirements**:
- Ad creation and targeting
- Real-time ad auction
- Ad delivery and tracking
- Analytics and reporting
- Handle millions of ads

**Scale Estimation**:
- **Ads**: Millions of active ads
- **Impressions**: Billions per day
- **Auction Requests**: Millions/second
- **Data**: Petabytes of ad data

**High-Level Design**:
```
Ad Request → Targeting → Auction → Ad Selection → Delivery
                ↓
          Bidding Service
                ↓
          Analytics Service
```

**Key Components**:
1. **Ad Service**: Ad creation and management
2. **Targeting Service**: User targeting
3. **Auction Service**: Real-time bidding
4. **Delivery Service**: Ad delivery
5. **Analytics Service**: Performance tracking

**Detailed Design**:
- **Targeting**: User attributes, interests
- **Auction**: Real-time bidding (RTB)
- **Delivery**: Ad serving, tracking
- **Analytics**: Click tracking, conversion
- **ML**: Ad ranking, optimization

**Trade-offs**:
- **Latency**: Lower latency vs better targeting
- **Revenue**: Higher revenue vs user experience
- **Privacy**: Targeting vs user privacy

---

### 5. Design a URL Shortening service like TinyURL

**Problem Statement**: Design a URL shortening service that converts long URLs into short, shareable links.

**Why This Question?**
- **Facebook Question**: Frequently asked
- **Social Media**: URL shortening for sharing
- **Scale**: Must handle billions of URLs

**Requirements**:
- Shorten long URLs
- Redirect short URLs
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
- **Storage**: Distributed database
- **Caching**: CDN, cache layer
- **Analytics**: Track clicks, referrers

**Trade-offs**:
- **Encoding**: Shorter URLs vs collision risk
- **Storage**: SQL vs NoSQL
- **Cache**: More cache vs freshness

---

### 6. Design Facebook Likes Feature with Live Updates

**Problem Statement**: Design a system that tracks likes on posts with real-time updates visible to all viewers.

**Why This Question?**
- **Facebook Question**: Core Facebook feature
- **Real-Time**: Live updates critical
- **Scale**: Billions of likes per day

**Requirements**:
- Track likes on posts
- Real-time updates
- Handle millions of concurrent users
- Efficient counting

**Scale Estimation**:
- **Likes**: Billions per day
- **Posts**: Billions of posts
- **Updates**: Millions per second
- **Storage**: Petabytes

**High-Level Design**:
```
User Likes → API → Like Service → Cache → Database
                    ↓
              WebSocket Service
                    ↓
              Real-Time Updates
```

**Key Components**:
1. **Like Service**: Handle likes
2. **Counter Service**: Like counting
3. **WebSocket Service**: Real-time updates
4. **Cache**: Redis for counters
5. **Database**: Persistent storage

**Detailed Design**:
- **Counting**: Approximate counting, batch updates
- **Real-Time**: WebSockets, pub-sub
- **Caching**: Redis counters
- **Storage**: Database for persistence
- **Optimization**: Batching, debouncing

**Trade-offs**:
- **Accuracy vs Performance**: Exact vs approximate counting
- **Real-Time vs Cost**: More real-time vs infrastructure
- **Storage**: More data vs faster queries

---

## 📝 Meta Interview Tips

1. **Social Graph**: Deep understanding of graph algorithms
2. **Feed Ranking**: ML-based ranking systems
3. **Real-Time**: WebSockets, real-time updates
4. **Scale**: Billions of users, posts, messages
5. **Privacy**: Privacy and security considerations

---

## 🔗 Related Resources

- [Meta LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [HLD Fundamentals](../../../04-Study-Roadmap/HLD-Fundamentals.md)
- [
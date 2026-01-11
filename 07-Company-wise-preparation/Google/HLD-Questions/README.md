# Google - High-Level Design Questions

Google-specific HLD questions focused on their massive scale and distributed systems.

## Common HLD Questions at Google

### 1. Design Google Search Engine

**Problem Statement**: Design a search engine that indexes billions of web pages and returns relevant results for user queries in milliseconds.

**Why This Question?**
- **Core Google Product**: Search is Google's primary product
- **Massive Scale**: Billions of pages, millions of queries per second
- **Complexity**: Ranking, indexing, crawling

**Requirements**:
- Index billions of web pages
- Handle millions of queries per second
- Return results in < 100ms
- Rank results by relevance

**Scale Estimation**:
- **Web Pages**: 50+ billion pages
- **Queries**: 100K+ queries/second
- **Index Size**: Petabytes of data
- **Crawl Rate**: Millions of pages/day

**High-Level Design**:
```
User Query → Query Parser → Index Servers → Ranking → Results
                ↓
          Query Cache
                ↓
          Search Index (Inverted Index)
                ↓
          Web Crawler → Indexer
```

**Key Components**:
1. **Web Crawler**: Fetches web pages
2. **Indexer**: Processes and indexes content
3. **Search Index**: Inverted index for fast lookup
4. **Ranking System**: PageRank, relevance algorithms
5. **Query Processor**: Parses and processes queries

**Detailed Design**:
- **Crawling**: Distributed crawlers, politeness, robots.txt
- **Indexing**: Inverted index, sharding by terms
- **Ranking**: PageRank, relevance signals, personalization
- **Caching**: Cache popular queries
- **Scaling**: Horizontal scaling, load balancing

**Trade-offs**:
- **Freshness vs Coverage**: More pages vs faster updates
- **Relevance vs Speed**: Better ranking vs faster results
- **Storage vs Performance**: More data vs faster queries

---

### 2. Design Google Maps

**Problem Statement**: Design a mapping service that provides directions, real-time traffic, and location-based services for millions of users.

**Why This Question?**
- **Google Product**: Maps is a core Google service
- **Real-Time**: Traffic updates, location tracking
- **Scale**: Global coverage, millions of users

**Requirements**:
- Provide turn-by-turn directions
- Real-time traffic updates
- Location search and geocoding
- Handle millions of concurrent users

**Scale Estimation**:
- **Users**: 1B+ monthly active users
- **Queries**: 1M+ route requests/second
- **Map Data**: Terabytes of map data
- **Traffic Updates**: Millions of updates/second

**High-Level Design**:
```
User Request → API Gateway → Route Service → Map Data → Traffic Service
                                      ↓
                                 Geocoding Service
                                      ↓
                                 Location Search
```

**Key Components**:
1. **Map Data Storage**: Road networks, POIs
2. **Route Calculator**: Pathfinding algorithms
3. **Traffic Service**: Real-time traffic data
4. **Geocoding Service**: Address to coordinates
5. **Location Search**: POI search

**Detailed Design**:
- **Map Data**: Graph representation of roads
- **Routing**: Dijkstra, A* algorithms with traffic
- **Traffic**: Real-time data from users, sensors
- **Caching**: Cache popular routes
- **CDN**: Serve map tiles globally

**Trade-offs**:
- **Accuracy vs Performance**: More accurate vs faster
- **Real-Time vs Cost**: Live updates vs infrastructure cost
- **Coverage vs Detail**: Global vs detailed maps

---

### 3. Design YouTube

**Problem Statement**: Design a video streaming platform that serves billions of videos to millions of concurrent viewers worldwide.

**Why This Question?**
- **Google Product**: YouTube is massive
- **Scale**: Billions of videos, petabytes of data
- **Complexity**: Upload, processing, streaming, recommendations

**Requirements**:
- Upload and process videos
- Stream videos globally
- Handle millions of concurrent viewers
- Recommend relevant videos

**Scale Estimation**:
- **Videos**: 500+ hours uploaded/minute
- **Viewers**: 2B+ monthly users
- **Storage**: Exabytes of video data
- **Bandwidth**: Petabytes/day

**High-Level Design**:
```
Upload → Processing Pipeline → Storage → CDN → Streaming
            ↓
      Transcoding Service
            ↓
      Thumbnail Generation
            ↓
      Recommendation Engine
```

**Key Components**:
1. **Upload Service**: Handle video uploads
2. **Processing Pipeline**: Transcoding, thumbnails
3. **Storage**: Object storage for videos
4. **CDN**: Global content delivery
5. **Recommendation**: Video recommendations

**Detailed Design**:
- **Upload**: Chunked upload, resumable
- **Processing**: Transcode to multiple formats
- **Storage**: Object storage (GCS), tiered storage
- **CDN**: Edge caching, adaptive bitrate
- **Recommendations**: ML-based recommendations

**Trade-offs**:
- **Quality vs Bandwidth**: Higher quality vs more bandwidth
- **Latency vs Cost**: Lower latency vs CDN cost
- **Storage vs Processing**: More formats vs storage cost

---

### 4. Design Gmail

**Problem Statement**: Design an email service that handles billions of emails, provides fast search, and ensures high availability.

**Why This Question?**
- **Google Product**: Gmail has billions of users
- **Scale**: Billions of emails, fast search
- **Features**: Labels, filters, spam detection

**Requirements**:
- Send and receive emails
- Fast search across billions of emails
- High availability (99.99%)
- Spam filtering

**Scale Estimation**:
- **Users**: 1.8B+ users
- **Emails**: Billions per day
- **Storage**: Petabytes of email data
- **Queries**: Millions of searches/day

**High-Level Design**:
```
SMTP/IMAP → Email Service → Storage → Search Index
                ↓
          Spam Filter
                ↓
          Label System
```

**Key Components**:
1. **Email Service**: Send/receive emails
2. **Storage**: Email storage (distributed)
3. **Search Index**: Fast email search
4. **Spam Filter**: ML-based spam detection
5. **Label System**: Email organization

**Detailed Design**:
- **Storage**: Shard by user, replicate
- **Search**: Inverted index, full-text search
- **Spam**: ML models, real-time filtering
- **Labels**: Metadata-based organization
- **Sync**: Real-time sync across devices

**Trade-offs**:
- **Search Speed vs Storage**: Faster search vs more storage
- **Spam Accuracy vs Performance**: Better detection vs latency
- **Sync vs Consistency**: Real-time vs eventual consistency

---

### 5. Design Google Drive

**Problem Statement**: Design a cloud storage service that allows users to store, sync, and share files across devices.

**Why This Question?**
- **Google Product**: Drive is a core service
- **Scale**: Billions of files, petabytes of data
- **Sync**: Real-time synchronization

**Requirements**:
- File upload and download
- Real-time sync across devices
- File sharing and permissions
- Version history

**Scale Estimation**:
- **Users**: 1B+ users
- **Files**: Trillions of files
- **Storage**: Exabytes of data
- **Sync Operations**: Millions/second

**High-Level Design**:
```
Client → API Gateway → File Service → Storage → Sync Service
                            ↓
                      Permission Service
                            ↓
                      Version Control
```

**Key Components**:
1. **File Service**: Upload/download files
2. **Storage**: Object storage (GCS)
3. **Sync Service**: Real-time synchronization
4. **Permission Service**: Sharing and access control
5. **Version Control**: File versioning

**Detailed Design**:
- **Upload**: Chunked upload, resumable
- **Storage**: Object storage, replication
- **Sync**: Event-driven sync, conflict resolution
- **Permissions**: Access control lists
- **Versioning**: Store file versions

**Trade-offs**:
- **Sync Speed vs Consistency**: Faster sync vs strong consistency
- **Storage vs Cost**: More versions vs storage cost
- **Real-Time vs Bandwidth**: Instant sync vs bandwidth usage

---

### 6. Design a URL Shortening service like TinyURL

**Problem Statement**: Design a URL shortening service that converts long URLs into short, shareable links.

**Why This Question?**
- **Google Question**: Frequently asked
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
- **Read/Write Ratio**: 100:1 (reads vs writes)

**High-Level Design**:
```
User → Shorten API → Hash Service → Storage → Short URL
                    ↓
              Long URL Storage
                    ↓
              Redirect Service
```

**Key Components**:
1. **Shorten Service**: Generate short URLs
2. **Hash Service**: URL hashing (Base62 encoding)
3. **Storage**: Key-value store for URL mapping
4. **Redirect Service**: Redirect short URLs
5. **Cache**: Cache popular URLs

**Detailed Design**:
- **Encoding**: Base62 encoding, 6-7 characters
- **Storage**: Key-value store, sharding
- **Redirect**: HTTP 301/302 redirects
- **Caching**: CDN, Redis cache
- **Database**: MySQL, NoSQL options

**Trade-offs**:
- **Encoding**: Shorter URLs vs collision risk
- **Storage**: SQL vs NoSQL
- **Cache**: More cache vs cost

---

### 7. Design Typeahead Suggestion/Autocomplete

**Problem Statement**: Design an autocomplete system that suggests queries as users type, like Google Search.

**Why This Question?**
- **Google Question**: Core Google feature
- **Real-Time**: Must be very fast (< 100ms)
- **Complexity**: Ranking suggestions

**Requirements**:
- Suggest queries as user types
- Return top K suggestions
- < 100ms response time
- Handle millions of queries

**Scale Estimation**:
- **Queries**: Millions per second
- **Suggestions**: Billions of query suggestions
- **Storage**: Terabytes
- **Response Time**: < 100ms

**High-Level Design**:
```
User Input → Trie/Prefix Tree → Ranking → Top K Suggestions
                    ↓
              Query Cache
                    ↓
              ML Models
```

**Key Components**:
1. **Trie/Prefix Tree**: Fast prefix matching
2. **Ranking Service**: Rank suggestions
3. **Query Cache**: Cache popular queries
4. **ML Models**: Personalized suggestions
5. **Storage**: Query history, trends

**Detailed Design**:
- **Data Structure**: Trie or prefix tree
- **Ranking**: Frequency, recency, personalization
- **Caching**: Cache per prefix
- **Storage**: Distributed storage
- **ML**: Personalized suggestions

**Trade-offs**:
- **Latency vs Accuracy**: Faster vs better suggestions
- **Storage**: More data vs faster lookup
- **Personalization**: Better suggestions vs privacy

---

### 8. Design a Distributed Metrics Logging and Aggregation System

**Problem Statement**: Design a system that collects, aggregates, and stores metrics from thousands of servers in real-time.

**Why This Question?**
- **Google Question**: Google has massive observability needs
- **Very Hard**: Complex distributed system
- **Scale**: Billions of metrics

**Requirements**:
- Collect metrics from thousands of servers
- Real-time aggregation
- Store time-series data
- Support queries and dashboards
- Handle billions of data points

**Scale Estimation**:
- **Servers**: Thousands
- **Metrics**: Millions per second
- **Data Points**: Billions per day
- **Storage**: Petabytes

**High-Level Design**:
```
Servers → Agents → Ingestion → Aggregation → Storage → Query
            ↓
      Time-Series DB
            ↓
      Dashboard Service
```

**Key Components**:
1. **Agents**: Collect metrics from servers
2. **Ingestion Service**: High-throughput ingestion
3. **Aggregation Service**: Real-time aggregation
4. **Time-Series DB**: Store time-series data
5. **Query Service**: Query and dashboard

**Detailed Design**:
- **Collection**: Agents, sampling
- **Ingestion**: Message queue, batching
- **Aggregation**: Real-time aggregation, windows
- **Storage**: Time-series DB, compression
- **Query**: Fast queries, dashboard

**Trade-offs**:
- **Resolution**: Higher resolution vs storage
- **Latency**: Lower latency vs accuracy
- **Storage**: More compression vs query speed

---

## 📝 Google Interview Tips

1. **Scale First**: Always think about massive scale
2. **Distributed Systems**: Deep understanding required
3. **Data Structures**: Efficient algorithms and data structures
4. **Real-Time**: Many systems need real-time updates
5. **Trade-offs**: Be ready to discuss trade-offs extensively

---

## 🔗 Related Resources

- [Google LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [HLD Fundamentals](../../../04-Study-Roadmap/HLD-Fundamentals.md)
- [
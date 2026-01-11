# Meta (Facebook) - Low-Level Design Questions

Meta-specific LLD questions focused on social networking and real-time systems.

## Common LLD Questions at Meta

### 1. Design Facebook News Feed

**Problem Statement**: Design a news feed system that shows personalized posts from friends and pages a user follows, ranked by relevance.

**Why This Question?**
- **Core Meta Product**: News feed is central to Facebook
- **Complexity**: Ranking algorithms, real-time updates
- **Scale**: Billions of posts, millions of users

**Key Design Patterns**:
- **Observer Pattern**: Feed updates when friends post
- **Strategy Pattern**: Different ranking algorithms
- **Factory Pattern**: Different post types

**Key Entities**:
- `Post`: User post
- `User`: Facebook user
- `Feed`: Personalized feed
- `RankingAlgorithm`: Feed ranking
- `Edge`: Social graph edge (friendship, follow)

**Approach**:
1. Model social graph (users, friendships)
2. Generate candidate posts from friends/pages
3. Rank posts using ML algorithms
4. Cache feed for performance
5. Real-time updates for new posts

**Edge Cases**:
- User with no friends
- Feed for new user
- Concurrent post creation
- Feed freshness vs performance

---

### 2. Design Facebook Messenger

**Problem Statement**: Design a messaging system that supports one-on-one and group chats with real-time message delivery.

**Why This Question?**
- **Meta Product**: Messenger is a core product
- **Real-Time**: WebSocket-based messaging
- **Scale**: Billions of messages/day

**Key Design Patterns**:
- **Mediator Pattern**: Chat room mediating messages
- **Observer Pattern**: Message delivery notifications
- **State Pattern**: Message states (sending, sent, delivered, read)

**Key Entities**:
- `Message`: Chat message
- `Chat`: Chat room (1-on-1 or group)
- `User`: Messenger user
- `MessageStatus`: Delivery status
- `Connection`: WebSocket connection

**Approach**:
1. Model chat and messages
2. Real-time delivery via WebSockets
3. Message persistence
4. Delivery status tracking
5. Group chat management

**Edge Cases**:
- User offline (queue messages)
- Message delivery failures
- Large group chats
- Message ordering

---

### 3. Design Instagram (Photo Sharing)

**Problem Statement**: Design a photo sharing platform with features like upload, feed, stories, and interactions.

**Why This Question?**
- **Meta Product**: Instagram is part of Meta
- **Media**: Photo/video processing
- **Social**: Follow system, feed

**Key Design Patterns**:
- **Observer Pattern**: Feed updates
- **Strategy Pattern**: Photo processing strategies
- **Factory Pattern**: Different media types

**Key Entities**:
- `Post`: Instagram post (photo/video)
- `Story`: Temporary content (24 hours)
- `User`: Instagram user
- `Feed`: User's feed
- `Hashtag`: Content tagging

**Approach**:
1. Photo upload and processing
2. Feed generation from follows
3. Story system (temporary content)
4. Interactions (like, comment)
5. Hashtag system

**Edge Cases**:
- Large photo files
- Concurrent likes/comments
- Story expiration
- Feed ranking

---

### 4. Design Facebook Graph API

**Problem Statement**: Design an API that provides access to Facebook's social graph, allowing queries about users, friends, and connections.

**Why This Question?**
- **Meta Product**: Graph API is core to Facebook
- **Graph**: Social graph queries
- **API Design**: RESTful API design

**Key Design Patterns**:
- **Facade Pattern**: Simplified API interface
- **Adapter Pattern**: Different data formats
- **Strategy Pattern**: Different query types

**Key Entities**:
- `GraphNode`: Node in social graph (User, Page, Post)
- `GraphEdge`: Edge in graph (Friendship, Like)
- `Query`: Graph query
- `APIEndpoint`: REST endpoint
- `Permission`: API permissions

**Approach**:
1. Model social graph
2. Design RESTful API
3. Implement graph queries
4. Handle permissions and privacy
5. Rate limiting and caching

**Edge Cases**:
- Privacy restrictions
- Large graph queries
- Rate limiting
- API versioning

---

## 📝 Meta Interview Tips

1. **Social Graph**: Deep understanding of graph algorithms
2. **Real-Time Systems**: WebSockets, real-time updates
3. **Ranking**: ML-based ranking algorithms
4. **Scale**: Billions of users, posts, messages
5. **Privacy**: Privacy and security considerations

---

## 🔗 Related Resources

- [Meta HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Design Patterns Overview](../../../01-LLD-Questions/Design-Patterns-Overview.md)

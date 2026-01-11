# Google - Low-Level Design Questions

Google-specific LLD questions focused on their products and engineering challenges.

## Common LLD Questions at Google

### 1. Design Google Docs (Collaborative Editor)

**Problem Statement**: Design a collaborative text editor like Google Docs where multiple users can edit simultaneously with real-time synchronization.

**Why This Question?**
- **Google Product**: Directly related to Google's core product
- **Complexity**: Tests understanding of operational transforms, conflict resolution
- **Real-World**: Demonstrates Google's engineering challenges

**Key Design Patterns**:
- **Operational Transform (OT)**: For conflict-free collaborative editing
- **Observer Pattern**: Notify users of changes
- **Command Pattern**: Undo/redo operations

**Key Entities**:
- `Document`: Main document entity
- `Operation`: Text operation (insert, delete, format)
- `User`: Document collaborator
- `Version`: Document version for conflict resolution
- `Cursor`: User's cursor position

**Approach**:
1. Model document as sequence of characters
2. Implement operational transform for concurrent edits
3. Handle conflict resolution
4. Real-time synchronization via WebSockets
5. Version control for document history

**Edge Cases**:
- Concurrent edits at same position
- Network latency and out-of-order operations
- User disconnection and reconnection
- Large documents (performance)

---

### 2. Design Google Drive (File Storage System)

**Problem Statement**: Design a file storage system like Google Drive with features like file upload, download, sharing, and versioning.

**Why This Question?**
- **Google Product**: Core Google service
- **Scale**: Tests understanding of distributed storage
- **Features**: File sharing, permissions, versioning

**Key Design Patterns**:
- **Composite Pattern**: Files and folders hierarchy
- **Observer Pattern**: File change notifications
- **Strategy Pattern**: Different storage backends

**Key Entities**:
- `File`: File entity with metadata
- `Folder`: Directory structure
- `Permission`: File sharing permissions
- `Version`: File version history
- `User`: Drive user

**Approach**:
1. Model file system hierarchy
2. Implement file upload/download
3. Handle file sharing and permissions
4. Version management
5. Search and indexing

**Edge Cases**:
- Large file uploads (chunking)
- Concurrent file modifications
- Permission conflicts
- Storage quota limits

---

### 3. Design Google Maps (Route Finding)

**Problem Statement**: Design a route finding system that calculates optimal routes between locations, considering traffic, distance, and time.

**Why This Question?**
- **Google Product**: Google Maps is a core product
- **Algorithm**: Tests graph algorithms (Dijkstra, A*)
- **Real-Time**: Traffic updates and dynamic routing

**Key Design Patterns**:
- **Strategy Pattern**: Different routing algorithms
- **Observer Pattern**: Traffic updates
- **Factory Pattern**: Creating different route types

**Key Entities**:
- `Location`: Geographic location
- `Route`: Path between locations
- `TrafficData`: Real-time traffic information
- `MapGraph`: Road network graph
- `RouteCalculator`: Route computation engine

**Approach**:
1. Model road network as graph
2. Implement routing algorithms (Dijkstra, A*)
3. Integrate real-time traffic data
4. Calculate multiple route options
5. Handle edge cases (road closures, accidents)

**Edge Cases**:
- No route available
- Real-time traffic updates
- Multiple route preferences
- Offline mode

---

### 4. Design Gmail (Email System)

**Problem Statement**: Design an email system with features like sending, receiving, searching, and organizing emails.

**Why This Question?**
- **Google Product**: Gmail is widely used
- **Scale**: Billions of emails
- **Search**: Fast email search is critical

**Key Design Patterns**:
- **Observer Pattern**: Email notifications
- **Strategy Pattern**: Different email providers
- **Command Pattern**: Email operations

**Key Entities**:
- `Email`: Email message
- `Folder`: Email organization (Inbox, Sent, etc.)
- `Label`: Email categorization
- `Attachment`: File attachments
- `SearchIndex`: Email search index

**Approach**:
1. Model email structure
2. Implement send/receive functionality
3. Email search and indexing
4. Folder and label management
5. Attachment handling

**Edge Cases**:
- Large attachments
- Email delivery failures
- Spam filtering
- Search across billions of emails

---

### 5. Design YouTube (Video Platform - Core Components)

**Problem Statement**: Design core components of YouTube including video upload, processing, streaming, and recommendations.

**Why This Question?**
- **Google Product**: YouTube is massive
- **Scale**: Billions of videos, millions of concurrent viewers
- **Complexity**: Video processing, CDN, recommendations

**Key Design Patterns**:
- **Observer Pattern**: Video processing pipeline
- **Strategy Pattern**: Different video formats
- **Factory Pattern**: Creating video objects

**Key Entities**:
- `Video`: Video entity
- `Channel`: Creator channel
- `Playlist`: Video collections
- `Comment`: User comments
- `Recommendation`: Video recommendations

**Approach**:
1. Video upload and processing
2. Video storage and CDN
3. Streaming delivery
4. Recommendation system
5. Comments and interactions

**Edge Cases**:
- Large video files
- Concurrent video processing
- Streaming failures
- Copyright detection

---

## 📝 Google Interview Tips

1. **Focus on Scale**: Google systems handle massive scale
2. **Distributed Systems**: Understand distributed system concepts
3. **Real-Time Systems**: Many Google products are real-time
4. **Search & Indexing**: Google is search-first company
5. **Data Structures**: Efficient data structures are critical

---

## 🔗 Related Resources

- [Google HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Design Patterns Overview](../../../01-LLD-Questions/Design-Patterns-Overview.md)

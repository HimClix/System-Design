# Microsoft - High-Level Design Questions

Microsoft-specific HLD questions focused on cloud services and enterprise software.

## Common HLD Questions at Microsoft

### 1. Design Microsoft Azure Blob Storage

**Problem Statement**: Design a distributed object storage system similar to AWS S3 that can store exabytes of data with high durability and availability.

**Why This Question?**
- **Azure Core Service**: Blob Storage is fundamental Azure service
- **Scale**: Exabytes of data
- **Durability**: High durability requirements

**Requirements**:
- Store and retrieve objects
- High durability (99.999999999%)
- High availability (99.9%)
- Support billions of objects
- Handle millions of requests/second

**Scale Estimation**:
- **Objects**: 100+ trillion objects
- **Storage**: Exabytes
- **Requests**: Millions/second
- **Durability**: 11 9's
- **Availability**: 99.9%

**High-Level Design**:
```
Client → API Gateway → Blob Service → Storage Nodes
                            ↓
                      Erasure Coding
                            ↓
                      Replication (LRS/GRS/ZRS)
```

**Key Components**:
1. **Blob Service**: PUT, GET, DELETE operations
2. **Metadata Service**: Object metadata
3. **Storage Nodes**: Object data storage
4. **Erasure Coding**: Data durability
5. **Replication**: LRS, GRS, ZRS options

**Detailed Design**:
- **Storage**: Erasure coding, replication
- **Replication Types**: LRS (local), GRS (geo), ZRS (zone)
- **Metadata**: Separate metadata service
- **Durability**: Multiple copies, erasure coding
- **Availability**: Multi-region, automatic failover
- **Performance**: Parallel reads, caching

**Trade-offs**:
- **Replication Type**: LRS (cheaper) vs GRS (more durable)
- **Durability vs Cost**: More redundancy vs cost
- **Consistency**: Strong vs eventual

---

### 2. Design Microsoft Teams

**Problem Statement**: Design a collaboration platform supporting chat, video calls, file sharing, and team management for enterprise users.

**Why This Question?**
- **Microsoft Product**: Teams is major Microsoft product
- **Enterprise**: Enterprise collaboration features
- **Scale**: Millions of users

**Requirements**:
- Real-time chat and messaging
- Video and audio calls
- File sharing and collaboration
- Team and channel management
- Handle millions of users

**Scale Estimation**:
- **Users**: 300M+ monthly active users
- **Messages**: Billions per day
- **Calls**: Millions of calls/day
- **Storage**: Petabytes of data
- **QPS**: 100K+ requests/second

**High-Level Design**:
```
Users → API Gateway → Services → Databases
              ↓
        Chat Service
              ↓
        Call Service (WebRTC)
              ↓
        File Service
              ↓
        Team Service
```

**Key Components**:
1. **Chat Service**: Real-time messaging
2. **Call Service**: Video/audio calls (WebRTC)
3. **File Service**: File sharing, collaboration
4. **Team Service**: Team and channel management
5. **Notification Service**: Real-time notifications

**Detailed Design**:
- **Chat**: WebSockets, message persistence
- **Calls**: WebRTC, media servers
- **Files**: SharePoint integration, versioning
- **Teams**: Hierarchical structure (org, team, channel)
- **Notifications**: Real-time push notifications

**Trade-offs**:
- **Real-Time vs Cost**: More real-time vs infrastructure
- **Storage**: More file versions vs cost
- **Calls**: Quality vs bandwidth

---

## 📝 Microsoft Interview Tips

1. **Cloud Services**: Azure, cloud infrastructure
2. **Enterprise**: Enterprise features, compliance
3. **Collaboration**: Real-time collaboration tools
4. **Productivity**: Office suite, Teams
5. **Scale**: Enterprise scale

---

## 🔗 Related Resources

- [Microsoft LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Storage Systems](../../../02-HLD-Questions/Storage-Systems/Questions.md)

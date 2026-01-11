# Adobe - High-Level Design Questions

Adobe-specific HLD questions focused on creative software and cloud services.

## Common HLD Questions at Adobe

### 1. Design Adobe Creative Cloud

**Problem Statement**: Design a cloud-based creative software platform that provides access to creative tools, file storage, and collaboration.

**Why This Question?**
- **Core Business**: Creative Cloud is Adobe's main product
- **Scale**: Millions of users, petabytes of files
- **Complexity**: Multiple services, real-time collaboration

**Requirements**:
- User authentication and authorization
- File storage and sync
- Creative tool access
- Real-time collaboration
- Handle millions of users

**Scale Estimation**:
- **Users**: 30M+ subscribers
- **Files**: Petabytes of creative files
- **Storage**: Exabytes of data
- **QPS**: 100K+ requests/second
- **Bandwidth**: Petabytes/day

**High-Level Design**:
```
Users → API Gateway → Services → Storage
              ↓
        Auth Service
              ↓
        File Service
              ↓
        Collaboration Service
              ↓
        Tool Service
```

**Key Components**:
1. **Auth Service**: Authentication, authorization
2. **File Service**: File storage, sync
3. **Collaboration Service**: Real-time collaboration
4. **Tool Service**: Creative tool access
5. **Storage**: Object storage for files

**Detailed Design**:
- **Storage**: Object storage, versioning
- **Sync**: Real-time file synchronization
- **Collaboration**: Real-time editing, comments
- **Tools**: Access to Photoshop, Illustrator, etc.
- **Performance**: CDN for file delivery

**Trade-offs**:
- **Sync**: Real-time vs eventual consistency
- **Storage**: More versions vs cost
- **Collaboration**: Lower latency vs infrastructure

---

## 📝 Adobe Interview Tips

1. **Creative Software**: Understanding of creative tools
2. **Cloud Services**: SaaS platform architecture
3. **File Storage**: Large file handling
4. **Collaboration**: Real-time collaboration
5. **Performance**: High-performance applications

---

## 🔗 Related Resources

- [Adobe LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Storage Systems](../../../02-HLD-Questions/Storage-Systems/Questions.md)

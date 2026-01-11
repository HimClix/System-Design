# Apple - High-Level Design Questions

Apple-specific HLD questions focused on consumer services and infrastructure.

## Common HLD Questions at Apple

### 1. Design Apple iCloud

**Problem Statement**: Design a cloud storage service that syncs files across Apple devices with high availability and security.

**Why This Question?**
- **Core Service**: iCloud is major Apple service
- **Scale**: Billions of devices, petabytes of data
- **Security**: Privacy and security critical

**Requirements**:
- File storage and sync
- Cross-device synchronization
- High availability
- End-to-end encryption
- Handle billions of devices

**Scale Estimation**:
- **Users**: 1B+ users
- **Devices**: Billions of devices
- **Storage**: Exabytes of data
- **Sync Operations**: Millions/second
- **QPS**: 100K+ requests/second

**High-Level Design**:
```
Devices → API Gateway → Services → Storage
              ↓
        Sync Service
              ↓
        Encryption Service
              ↓
        Storage Service
```

**Key Components**:
1. **Sync Service**: Cross-device synchronization
2. **Storage Service**: File storage
3. **Encryption Service**: End-to-end encryption
4. **Device Service**: Device management
5. **Auth Service**: Authentication

**Detailed Design**:
- **Storage**: Object storage, versioning
- **Sync**: Event-driven sync, conflict resolution
- **Encryption**: End-to-end encryption, key management
- **Devices**: Device registration, sync
- **Performance**: CDN, edge caching

**Trade-offs**:
- **Encryption**: Security vs performance
- **Sync**: Real-time vs battery/bandwidth
- **Storage**: More versions vs cost

---

## 📝 Apple Interview Tips

1. **Consumer Services**: Understanding of consumer services
2. **Privacy**: Privacy and security focus
3. **Cross-Platform**: iOS, macOS, web
4. **Performance**: High-performance applications
5. **User Experience**: Focus on UX

---

## 🔗 Related Resources

- [Apple LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Storage Systems](../../../02-HLD-Questions/Storage-Systems/Questions.md)

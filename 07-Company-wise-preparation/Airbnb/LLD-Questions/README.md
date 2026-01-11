# Airbnb - Low-Level Design Questions

Airbnb-specific LLD questions focused on travel and hospitality platform.

## Common LLD Questions at Airbnb

### 1. Design File System

**Problem Statement**: Design a file system that supports file operations like create, read, update, delete, and directory navigation.

**Why This Question?**
- **Airbnb Question**: Asked in interviews
- **File Operations**: Understanding file system operations
- **Data Structures**: Tree structures, path resolution

**Key Design Patterns**:
- **Composite Pattern**: Files and directories
- **Command Pattern**: File operations

**Key Entities**:
- `FileSystem`: Main file system
- `File`: File entity
- `Directory`: Directory entity
- `Path`: File path
- `Metadata`: File metadata

**Approach**:
1. Model file system hierarchy
2. Implement file operations
3. Path resolution
4. Directory navigation
5. Handle edge cases

**Edge Cases**:
- Invalid paths
- Circular references
- Permission issues
- Large directory trees
- Concurrent operations

---

### 2. Design In-Memory File System

**Problem Statement**: Design an in-memory file system that supports file operations without disk persistence.

**Why This Question?**
- **Airbnb Question**: Asked in interviews
- **Memory Management**: Efficient memory usage
- **Performance**: Fast in-memory operations

**Key Design Patterns**:
- **Composite Pattern**: Files and directories
- **Flyweight Pattern**: Memory optimization

**Key Entities**:
- `InMemoryFileSystem`: Main file system
- `File`: File entity
- `Directory`: Directory entity
- `Content`: File content

**Approach**:
1. Model in-memory structure
2. Implement file operations
3. Memory optimization
4. Handle large files
5. Performance optimization

**Edge Cases**:
- Memory constraints
- Large files
- Path resolution
- Concurrent operations
- Memory leaks

---

## 📝 Airbnb Interview Tips

1. **Travel/Hospitality**: Understanding of travel domain
2. **Search**: Property search and filtering
3. **Booking**: Reservation systems
4. **Payments**: Payment processing
5. **Scale**: Millions of listings, bookings

---

## 🔗 Related Resources

- [Airbnb HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)

# Walmart - Low-Level Design Questions

Walmart-specific LLD questions focused on retail and e-commerce systems.

## Common LLD Questions at Walmart

### 1. Design a Shopping Cart

**Problem Statement**: Design a shopping cart system that allows users to add items, update quantities, and persist cart across sessions.

**Why This Question?**
- **Core Feature**: Shopping cart is fundamental
- **Persistence**: Cart across devices and sessions
- **Business Logic**: Pricing, discounts, inventory

**Key Design Patterns**:
- **State Pattern**: Cart states (active, abandoned, converted)
- **Strategy Pattern**: Different pricing strategies
- **Observer Pattern**: Price change notifications

**Key Entities**:
- `Cart`: Shopping cart
- `CartItem`: Item in cart
- `Product`: Product catalog
- `Pricing`: Price calculation
- `Discount`: Discount rules

**Approach**:
1. Model cart and cart items
2. Add/remove/update items
3. Calculate totals with discounts
4. Persist cart (database, cache)
5. Handle concurrent updates

**Edge Cases**:
- Product price changes
- Product out of stock
- Concurrent cart updates
- Cart expiration
- Discount expiration

---

### 2. Design a Custom HashMap

**Problem Statement**: Design a custom hash map implementation with collision handling and dynamic resizing.

**Why This Question?**
- **Walmart Question**: Asked in interviews
- **Data Structures**: Understanding hash maps
- **Performance**: Efficient key-value storage

**Key Design Patterns**:
- **Strategy Pattern**: Different collision resolution strategies

**Key Entities**:
- `HashMap`: Main hash map
- `Bucket`: Hash bucket
- `Entry`: Key-value pair
- `HashFunction`: Hash function

**Approach**:
1. Design hash map structure
2. Implement hash function
3. Handle collisions (chaining, open addressing)
4. Dynamic resizing
5. Performance optimization

**Edge Cases**:
- Hash collisions
- Load factor management
- Resizing operations
- Null keys/values
- Concurrent access

---

### 3. Design a Connection Pool with an Internal Request Queue

**Problem Statement**: Design a connection pool that manages database connections with a request queue.

**Why This Question?**
- **Walmart Question**: Asked in interviews
- **Resource Management**: Efficient connection management
- **Performance**: Connection reuse

**Key Design Patterns**:
- **Object Pool Pattern**: Connection pooling
- **Queue Pattern**: Request queue

**Key Entities**:
- `ConnectionPool`: Main pool
- `Connection`: Database connection
- `RequestQueue`: Request queue
- `PoolConfig`: Pool configuration

**Approach**:
1. Design connection pool
2. Connection lifecycle management
3. Request queue implementation
4. Connection allocation/deallocation
5. Handle edge cases

**Edge Cases**:
- Pool exhaustion
- Connection timeouts
- Request queue overflow
- Connection failures
- Concurrent requests

---

## 📝 Walmart Interview Tips

1. **Retail/E-commerce**: Understanding of retail domain
2. **Scale**: Massive scale (largest retailer)
3. **Inventory**: Complex inventory management
4. **Supply Chain**: Supply chain systems
5. **Performance**: High-performance systems

---

## 🔗 Related Resources

- [Walmart HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)

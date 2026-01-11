# WayFair - Low-Level Design Questions

WayFair-specific LLD questions focused on e-commerce and inventory management.

## Common LLD Questions at WayFair

### 1. Design an order and inventory management system - Multi-Threaded

**Problem Statement**: Design an order and inventory management system that handles concurrent orders and prevents overselling.

**Why This Question?**
- **Core System**: Orders and inventory are critical
- **Multi-Threading**: Concurrent order processing
- **Concurrency**: Handle race conditions

**Key Design Patterns**:
- **State Pattern**: Order and inventory states
- **Observer Pattern**: Inventory updates
- **Strategy Pattern**: Different reservation strategies

**Key Entities**:
- `Order`: Customer order
- `OrderItem`: Items in order
- `Inventory`: Stock levels
- `Reservation`: Stock reservation
- `Warehouse`: Storage location

**Approach**:
1. Model order and inventory entities
2. Thread-safe inventory operations
3. Order processing pipeline
4. Inventory reservation logic
5. Prevent overselling

**Edge Cases**:
- Concurrent reservations
- Negative stock prevention
- Order cancellation
- Inventory reconciliation
- Multi-warehouse inventory

---

### 2. Design a Leaderboard for Fantasy Teams

**Problem Statement**: Design a leaderboard system that ranks fantasy teams based on scores and updates in real-time.

**Why This Question?**
- **WayFair Question**: Asked in interviews
- **Real-Time**: Real-time score updates
- **Ranking**: Efficient ranking algorithms

**Key Design Patterns**:
- **Observer Pattern**: Score updates
- **Strategy Pattern**: Different ranking algorithms

**Key Entities**:
- `Leaderboard`: Main leaderboard
- `Team`: Fantasy team
- `Score`: Team score
- `Rank`: Team ranking

**Approach**:
1. Model leaderboard and teams
2. Score calculation
3. Ranking algorithm
4. Real-time updates
5. Efficient queries

**Edge Cases**:
- Tied scores
- Concurrent score updates
- Large number of teams
- Ranking updates
- Performance optimization

---

## 📝 WayFair Interview Tips

1. **E-commerce**: Understanding of e-commerce domain
2. **Inventory Management**: Complex inventory systems
3. **Concurrency**: Multi-threading and synchronization
4. **Real-Time Systems**: Real-time updates and rankings
5. **Scale**: Handle high order volume

---

## 🔗 Related Resources

- [WayFair HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)

# Swiggy - Low-Level Design Questions

Swiggy-specific LLD questions focused on food delivery and logistics.

## Common LLD Questions at Swiggy

### 1. Design Swiggy Order Management System

**Problem Statement**: Design an order management system for food delivery that handles order placement, restaurant acceptance, delivery assignment, and real-time tracking.

**Why This Question?**
- **Core Swiggy System**: Orders are critical
- **State Management**: Complex order lifecycle
- **Real-Time**: Real-time order tracking

**Key Design Patterns**:
- **State Pattern**: Order states (Placed, Confirmed, Preparing, Out for Delivery, Delivered)
- **Observer Pattern**: Order status updates
- **Strategy Pattern**: Delivery partner assignment

**Key Entities**:
- `Order`: Food order
- `Restaurant`: Restaurant partner
- `DeliveryPartner`: Delivery person
- `OrderItem`: Food items in order
- `Location`: Delivery location

**Approach**:
1. Model order and order items
2. Order state management
3. Restaurant assignment
4. Delivery partner matching
5. Real-time tracking

**Edge Cases**:
- Restaurant unavailable
- Item out of stock
- Delivery partner not available
- Order cancellation
- Payment failure

---

### 2. Design Swiggy Delivery Partner Matching

**Problem Statement**: Design a system that matches delivery partners with orders based on location, availability, and current load.

**Why This Question?**
- **Core Algorithm**: Delivery matching is critical
- **Optimization**: Minimize delivery time
- **Real-Time**: Real-time matching

**Key Design Patterns**:
- **Strategy Pattern**: Different matching algorithms
- **Observer Pattern**: Location updates
- **Factory Pattern**: Creating match strategies

**Key Entities**:
- `DeliveryPartner`: Available delivery person
- `Order`: Order to be delivered
- `Match`: Delivery partner-order match
- `Location`: Geographic coordinates
- `MatchingAlgorithm`: Matching logic

**Approach**:
1. Track delivery partner locations
2. Find nearby delivery partners
3. Consider current load and availability
4. Assign best match
5. Handle match conflicts

**Edge Cases**:
- No delivery partners available
- Delivery partner cancellation
- Multiple orders for same partner
- Concurrent matching
- Distance optimization

---

## 📝 Swiggy Interview Tips

1. **Food Delivery**: Understand food delivery domain
2. **Real-Time Systems**: Location tracking, real-time updates
3. **Matching Algorithms**: Optimize delivery time
4. **State Management**: Complex order states
5. **Scale**: Millions of orders

---

## 🔗 Related Resources

- [Swiggy HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Food Delivery Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#21-design-online-food-delivery-service-like-swiggy)

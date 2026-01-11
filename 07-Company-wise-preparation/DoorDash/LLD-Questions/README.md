# DoorDash - Low-Level Design Questions

DoorDash-specific LLD questions focused on food delivery and logistics.

## Common LLD Questions at DoorDash

### 1. Design DoorDash Order Management System

**Problem Statement**: Design an order management system for food delivery that handles order placement, restaurant acceptance, delivery assignment, and real-time tracking.

**Why This Question?**
- **Core System**: Orders are critical for DoorDash
- **State Management**: Complex order lifecycle
- **Real-Time**: Real-time order tracking

**Key Design Patterns**:
- **State Pattern**: Order states (Placed, Confirmed, Preparing, Out for Delivery, Delivered)
- **Observer Pattern**: Order status updates
- **Strategy Pattern**: Delivery partner assignment

**Key Entities**:
- `Order`: Food order
- `Restaurant`: Restaurant partner
- `Dasher`: Delivery person
- `OrderItem`: Food items
- `Location`: Delivery location

**Approach**:
1. Model order and order items
2. Order state management
3. Restaurant assignment
4. Dasher assignment
5. Real-time tracking

**Edge Cases**:
- Restaurant unavailable
- Item out of stock
- Dasher not available
- Order cancellation
- Payment failure

---

### 2. Design DoorDash Review and Rating System

**Problem Statement**: Design a system that allows users to review and rate restaurants and food items, handling large-scale data and user interactions.

**Why This Question?**
- **Common Question**: Asked in DoorDash interviews
- **Scale**: Millions of reviews
- **Aggregation**: Rating aggregation

**Key Design Patterns**:
- **Observer Pattern**: Review notifications
- **Strategy Pattern**: Rating aggregation strategies
- **Factory Pattern**: Different review types

**Key Entities**:
- `Review`: User review
- `Rating`: Star rating
- `Restaurant`: Restaurant being reviewed
- `FoodItem`: Food item rating
- `AggregatedRating`: Average rating

**Approach**:
1. Model review and rating entities
2. Review creation and validation
3. Rating aggregation
4. Review search and filtering
5. Spam prevention

**Edge Cases**:
- Duplicate reviews
- Review moderation
- Rating calculation edge cases
- Concurrent reviews
- Review deletion

---

## 📝 DoorDash Interview Tips

1. **Food Delivery**: Understand food delivery domain
2. **Real-Time Systems**: Location tracking, real-time updates
3. **Matching Algorithms**: Optimize delivery time
4. **State Management**: Complex order states
5. **Scale**: Millions of orders

---

## 🔗 Related Resources

- [DoorDash HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Food Delivery Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#21-design-online-food-delivery-service-like-swiggy)

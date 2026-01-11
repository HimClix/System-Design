# DoorDash - High-Level Design Questions

DoorDash-specific HLD questions focused on food delivery at scale.

## Common HLD Questions at DoorDash

### 1. Design DoorDash (Food Delivery Platform)

**Problem Statement**: Design a food delivery platform that connects customers, restaurants, and delivery partners (Dashers) with real-time order tracking.

**Why This Question?**
- **Core Business**: Food delivery is DoorDash's business
- **Scale**: Millions of orders, thousands of restaurants
- **Real-Time**: Real-time tracking and updates

**Requirements**:
- Restaurant and menu management
- Order placement and tracking
- Dasher assignment
- Real-time tracking
- Payment processing
- Handle millions of users

**Scale Estimation**:
- **Users**: 30M+ active users
- **Orders**: Millions per day
- **Restaurants**: 100K+ restaurants
- **Dashers**: 1M+ Dashers
- **QPS**: 50K+ requests/second

**High-Level Design**:
```
Customers → API Gateway → Services → Databases
                ↓
          Order Service
                ↓
          Restaurant Service
                ↓
          Dasher Service
                ↓
          Tracking Service
```

**Key Components**:
1. **Order Service**: Order management
2. **Restaurant Service**: Restaurant and menu management
3. **Dasher Service**: Dasher matching and assignment
4. **Tracking Service**: Real-time order tracking
5. **Payment Service**: Payment processing

**Detailed Design**:
- **Orders**: State machine, event-driven
- **Restaurants**: Menu management, availability
- **Dashers**: Geospatial matching, assignment
- **Tracking**: Real-time location updates
- **Payments**: Split payments

**Trade-offs**:
- **Delivery Time**: Faster delivery vs cost
- **Matching**: Better matches vs latency
- **Tracking**: More updates vs battery

---

## 📝 DoorDash Interview Tips

1. **Food Delivery**: Understand food delivery domain
2. **Real-Time Systems**: Location tracking, WebSockets
3. **Matching Algorithms**: Optimize delivery time
4. **State Management**: Complex order lifecycle
5. **Scale**: Millions of orders

---

## 🔗 Related Resources

- [DoorDash LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Food Delivery Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#21-design-online-food-delivery-service-like-swiggy)

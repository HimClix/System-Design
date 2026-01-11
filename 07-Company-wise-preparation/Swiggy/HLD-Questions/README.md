# Swiggy - High-Level Design Questions

Swiggy-specific HLD questions focused on food delivery at scale.

## Common HLD Questions at Swiggy

### 1. Design Swiggy (Food Delivery Platform)

**Problem Statement**: Design a food delivery platform that connects customers, restaurants, and delivery partners with real-time order tracking and handles millions of orders daily.

**Why This Question?**
- **Core Business**: Food delivery is Swiggy's business
- **Scale**: Millions of orders, thousands of restaurants
- **Real-Time**: Real-time tracking and updates

**Requirements**:
- Restaurant and menu management
- Order placement and tracking
- Delivery partner assignment
- Real-time tracking
- Payment processing
- Handle millions of users

**Scale Estimation**:
- **Users**: 50M+ active users
- **Orders**: Millions per day
- **Restaurants**: 100K+ restaurants
- **Delivery Partners**: 200K+ delivery partners
- **QPS**: 50K+ requests/second

**High-Level Design**:
```
Customers → API Gateway → Services → Databases
                ↓
          Order Service
                ↓
          Restaurant Service
                ↓
          Delivery Service
                ↓
          Tracking Service
                ↓
          Payment Service
```

**Key Components**:
1. **Order Service**: Order management
2. **Restaurant Service**: Restaurant and menu management
3. **Delivery Service**: Delivery partner matching
4. **Tracking Service**: Real-time order tracking
5. **Payment Service**: Payment processing
6. **Notification Service**: Order updates

**Detailed Design**:
- **Orders**: State machine, event-driven architecture
- **Restaurants**: Menu management, availability
- **Delivery**: Geospatial matching, assignment algorithm
- **Tracking**: Real-time location updates, WebSockets
- **Payments**: Split payments (restaurant, delivery, platform)
- **Notifications**: Push notifications, SMS

**Trade-offs**:
- **Delivery Time**: Faster delivery vs cost
- **Matching**: Better matches vs latency
- **Tracking**: More updates vs battery/bandwidth

---

## 📝 Swiggy Interview Tips

1. **Food Delivery**: Understand food delivery domain
2. **Real-Time Systems**: Location tracking, WebSockets
3. **Matching Algorithms**: Optimize delivery time
4. **State Management**: Complex order lifecycle
5. **Scale**: Millions of orders, real-time tracking

---

## 🔗 Related Resources

- [Swiggy LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Food Delivery Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#21-design-online-food-delivery-service-like-swiggy)

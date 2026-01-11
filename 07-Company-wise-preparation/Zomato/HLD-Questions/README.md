# Zomato - High-Level Design Questions

Zomato-specific HLD questions focused on food delivery and restaurant discovery.

## Common HLD Questions at Zomato

### 1. Design Zomato (Food Delivery & Discovery Platform)

**Problem Statement**: Design a platform that helps users discover restaurants and order food, with real-time tracking and delivery management.

**Why This Question?**
- **Core Business**: Food delivery and discovery
- **Scale**: Millions of users, thousands of restaurants
- **Features**: Discovery, ordering, delivery

**Requirements**:
- Restaurant discovery and search
- Order placement and tracking
- Delivery partner assignment
- Real-time tracking
- Payment processing
- Handle millions of users

**Scale Estimation**:
- **Users**: 50M+ active users
- **Orders**: Millions per day
- **Restaurants**: 100K+ restaurants
- **Delivery Partners**: 200K+ partners
- **QPS**: 50K+ requests/second

**High-Level Design**:
```
Users → API Gateway → Services → Databases
              ↓
        Discovery Service
              ↓
        Order Service
              ↓
        Delivery Service
              ↓
        Tracking Service
```

**Key Components**:
1. **Discovery Service**: Restaurant search and discovery
2. **Order Service**: Order management
3. **Delivery Service**: Delivery partner matching
4. **Tracking Service**: Real-time order tracking
5. **Payment Service**: Payment processing

**Detailed Design**:
- **Discovery**: Search index, location-based, filters
- **Orders**: State machine, event-driven
- **Delivery**: Geospatial matching, assignment
- **Tracking**: Real-time location updates
- **Payments**: Split payments

**Trade-offs**:
- **Discovery**: More results vs relevance
- **Delivery**: Faster delivery vs cost
- **Tracking**: More updates vs battery

---

## 📝 Zomato Interview Tips

1. **Food Delivery**: Understand food delivery domain
2. **Restaurant Discovery**: Search, filtering, recommendations
3. **Real-Time Systems**: Location tracking, WebSockets
4. **State Management**: Complex order lifecycle
5. **Scale**: Millions of orders, restaurants

---

## 🔗 Related Resources

- [Zomato LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Food Delivery Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#21-design-online-food-delivery-service-like-swiggy)

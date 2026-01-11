# Zomato - Low-Level Design Questions

Zomato-specific LLD questions focused on food delivery and restaurant discovery.

## Common LLD Questions at Zomato

### 1. Design Zomato Restaurant Discovery System

**Problem Statement**: Design a system that helps users discover restaurants based on location, cuisine, ratings, and other filters.

**Why This Question?**
- **Core Feature**: Restaurant discovery is key
- **Search**: Restaurant search and filtering
- **Recommendations**: Personalized recommendations

**Key Design Patterns**:
- **Strategy Pattern**: Different search algorithms
- **Factory Pattern**: Creating search queries
- **Observer Pattern**: Restaurant updates

**Key Entities**:
- `Restaurant`: Restaurant entity
- `Cuisine`: Cuisine type
- `Location`: Restaurant location
- `Rating`: Restaurant rating
- `Filter`: Search filters

**Approach**:
1. Model restaurant and attributes
2. Location-based search
3. Filter and sort restaurants
4. Rating and review integration
5. Recommendation system

**Edge Cases**:
- No restaurants found
- Location accuracy
- Filter combinations
- Rating aggregation
- Restaurant availability

---

### 2. Design Zomato Order Management System

**Problem Statement**: Design an order management system for food delivery with restaurant assignment, delivery tracking, and payment processing.

**Why This Question?**
- **Core System**: Orders are critical
- **State Management**: Complex order lifecycle
- **Integration**: Multiple services

**Key Design Patterns**:
- **State Pattern**: Order states
- **Observer Pattern**: Order status updates
- **Strategy Pattern**: Delivery assignment

**Key Entities**:
- `Order`: Food order
- `Restaurant`: Restaurant partner
- `DeliveryPartner`: Delivery person
- `OrderItem`: Food items
- `Payment`: Payment processing

**Approach**:
1. Model order and order items
2. Order state management
3. Restaurant assignment
4. Delivery partner matching
5. Payment processing

**Edge Cases**:
- Restaurant unavailable
- Item out of stock
- Delivery partner not available
- Order cancellation
- Payment failure

---

## 📝 Zomato Interview Tips

1. **Food Delivery**: Understand food delivery domain
2. **Restaurant Discovery**: Search, filtering, recommendations
3. **Real-Time Systems**: Location tracking, real-time updates
4. **State Management**: Complex order states
5. **Scale**: Millions of orders, restaurants

---

## 🔗 Related Resources

- [Zomato HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Food Delivery Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#21-design-online-food-delivery-service-like-swiggy)

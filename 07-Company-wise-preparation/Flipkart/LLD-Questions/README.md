# Flipkart - Low-Level Design Questions

Flipkart-specific LLD questions focused on Indian e-commerce and logistics.

## Common LLD Questions at Flipkart

### 1. Design Flipkart Shopping Cart

**Problem Statement**: Design a shopping cart system for Indian e-commerce with support for multiple sellers, COD (Cash on Delivery), and regional pricing.

**Why This Question?**
- **Core Feature**: Shopping cart is fundamental
- **Indian Context**: COD, multiple sellers
- **Business Logic**: Complex pricing rules

**Key Design Patterns**:
- **State Pattern**: Cart states
- **Strategy Pattern**: Different payment methods
- **Observer Pattern**: Price change notifications

**Key Entities**:
- `Cart`: Shopping cart
- `CartItem`: Item in cart
- `Seller`: Product seller
- `Pricing`: Price calculation
- `PaymentMethod`: Payment method (COD, online)

**Approach**:
1. Model cart and cart items
2. Support multiple sellers
3. Handle COD option
4. Calculate totals with taxes
5. Persist cart across sessions

**Edge Cases**:
- Items from different sellers
- COD availability by location
- Price changes
- Product out of stock
- Concurrent cart updates

---

### 2. Design Flipkart Order Fulfillment System

**Problem Statement**: Design an order fulfillment system that handles multiple sellers, inventory management, and logistics coordination.

**Why This Question?**
- **Core System**: Fulfillment is critical
- **Multi-Seller**: Multiple sellers per order
- **Logistics**: Coordination with logistics partners

**Key Design Patterns**:
- **State Pattern**: Fulfillment states
- **Observer Pattern**: Fulfillment updates
- **Strategy Pattern**: Different fulfillment strategies

**Key Entities**:
- `Order`: Customer order
- `OrderItem`: Items in order
- `Seller`: Product seller
- `Fulfillment`: Order fulfillment
- `Shipment`: Shipping information

**Approach**:
1. Model order and fulfillment
2. Split orders by seller
3. Inventory reservation
4. Logistics assignment
5. Tracking and updates

**Edge Cases**:
- Partial fulfillment
- Seller cancellation
- Logistics delays
- Multiple shipments per order
- Return processing

---

## 📝 Flipkart Interview Tips

1. **Indian E-commerce**: Understanding of Indian market
2. **Multi-Seller**: Multiple sellers, marketplace model
3. **Logistics**: Indian logistics challenges
4. **Payment**: COD, Indian payment methods
5. **Scale**: Millions of orders, products

---

## 🔗 Related Resources

- [Flipkart HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [E-commerce Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#1-design-an-e-commerce-platform-core-components)

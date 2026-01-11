# Shopify - Low-Level Design Questions

Shopify-specific LLD questions focused on e-commerce platform and merchant tools.

## Common LLD Questions at Shopify

### 1. Design Shopify Order Management System

**Problem Statement**: Design an order management system for e-commerce that handles order creation, processing, fulfillment, and tracking for merchants.

**Why This Question?**
- **Core System**: Orders are critical for e-commerce
- **Multi-Tenant**: Support multiple merchants
- **State Management**: Complex order lifecycle

**Key Design Patterns**:
- **State Pattern**: Order states
- **Observer Pattern**: Order status notifications
- **Strategy Pattern**: Different fulfillment strategies

**Key Entities**:
- `Order`: Customer order
- `Merchant`: Shopify merchant
- `OrderItem`: Items in order
- `Fulfillment`: Order fulfillment
- `Payment`: Payment processing

**Approach**:
1. Model order and order items
2. Multi-tenant order management
3. Order state transitions
4. Fulfillment processing
5. Payment integration

**Edge Cases**:
- Payment failure
- Partial fulfillment
- Order cancellation
- Multi-currency orders
- Tax calculations

---

### 2. Design Shopify Inventory Management

**Problem Statement**: Design an inventory management system that tracks stock levels across multiple locations and prevents overselling.

**Why This Question?**
- **Core Feature**: Inventory is essential
- **Multi-Location**: Multiple warehouses/locations
- **Concurrency**: Handle concurrent orders

**Key Design Patterns**:
- **State Pattern**: Inventory states
- **Observer Pattern**: Low stock alerts
- **Strategy Pattern**: Different reservation strategies

**Key Entities**:
- `Product`: Merchant product
- `Inventory`: Stock levels
- `Location`: Warehouse/location
- `Reservation`: Stock reservation
- `StockMovement`: Inventory transactions

**Approach**:
1. Track inventory per product/location
2. Multi-location inventory
3. Reserve stock for orders
4. Prevent overselling
5. Low stock alerts

**Edge Cases**:
- Concurrent reservations
- Negative stock prevention
- Multi-location transfers
- Reservation expiration
- Stock reconciliation

---

## 📝 Shopify Interview Tips

1. **E-commerce**: Understanding of e-commerce domain
2. **Multi-Tenant**: Support multiple merchants
3. **Scale**: Millions of merchants, orders
4. **Business Logic**: Complex business rules
5. **Integrations**: Payment, shipping integrations

---

## 🔗 Related Resources

- [Shopify HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [E-commerce Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#1-design-an-e-commerce-platform-core-components)

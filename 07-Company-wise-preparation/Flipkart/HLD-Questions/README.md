# Flipkart - High-Level Design Questions

Flipkart-specific HLD questions focused on Indian e-commerce at scale.

## Common HLD Questions at Flipkart

### 1. Design Flipkart (E-commerce Marketplace)

**Problem Statement**: Design an e-commerce marketplace that connects buyers and sellers, handles millions of products, and processes orders with logistics coordination.

**Why This Question?**
- **Core Business**: E-commerce marketplace
- **Scale**: Millions of products, orders
- **Indian Context**: COD, logistics, multiple sellers

**Requirements**:
- Product catalog from multiple sellers
- Shopping cart and checkout
- Order management
- Payment processing (COD, online)
- Logistics coordination
- Handle millions of users

**Scale Estimation**:
- **Users**: 400M+ registered users
- **Products**: 150M+ products
- **Orders**: Millions per day
- **Sellers**: 100K+ sellers
- **QPS**: 100K+ requests/second

**High-Level Design**:
```
Buyers/Sellers → API Gateway → Services → Databases
                        ↓
                  Product Service
                        ↓
                  Order Service
                        ↓
                  Payment Service
                        ↓
                  Logistics Service
```

**Key Components**:
1. **Product Service**: Product catalog, search
2. **Order Service**: Order management
3. **Payment Service**: Payment processing (COD, online)
4. **Logistics Service**: Shipping coordination
5. **Seller Service**: Seller management

**Detailed Design**:
- **Products**: Multi-seller catalog, search index
- **Orders**: Split by seller, fulfillment
- **Payments**: COD, online payments, escrow
- **Logistics**: Multiple logistics partners
- **Inventory**: Seller inventory management

**Trade-offs**:
- **COD vs Online**: COD (more sales) vs risk
- **Multi-Seller**: More sellers vs complexity
- **Logistics**: Faster delivery vs cost

---

## 📝 Flipkart Interview Tips

1. **Indian E-commerce**: Understanding of Indian market
2. **Marketplace**: Multi-seller platform
3. **Logistics**: Indian logistics challenges
4. **Payment**: COD, Indian payment methods
5. **Scale**: Millions of products, orders

---

## 🔗 Related Resources

- [Flipkart LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [E-commerce Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#1-design-an-e-commerce-platform-core-components)

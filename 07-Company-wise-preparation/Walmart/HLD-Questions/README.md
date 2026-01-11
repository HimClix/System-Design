# Walmart - High-Level Design Questions

Walmart-specific HLD questions focused on retail and e-commerce at massive scale.

## Common HLD Questions at Walmart

### 1. Design Walmart (Retail & E-commerce Platform)

**Problem Statement**: Design a retail and e-commerce platform that handles millions of products, orders, and inventory across thousands of stores.

**Why This Question?**
- **Core Business**: Retail is Walmart's business
- **Massive Scale**: Largest retailer, billions in revenue
- **Complexity**: Multi-channel (online, stores), supply chain

**Requirements**:
- Product catalog and search
- Order management
- Inventory management (stores + online)
- Supply chain coordination
- Handle millions of products

**Scale Estimation**:
- **Products**: 100M+ products
- **Stores**: 10K+ stores
- **Orders**: Millions per day
- **QPS**: 100K+ requests/second
- **Storage**: Petabytes of data

**High-Level Design**:
```
Customers → API Gateway → Services → Databases
                ↓
          Product Service
                ↓
          Order Service
                ↓
          Inventory Service (Stores + Online)
                ↓
          Supply Chain Service
```

**Key Components**:
1. **Product Service**: Catalog, search
2. **Order Service**: Order management
3. **Inventory Service**: Multi-channel inventory
4. **Supply Chain Service**: Supply chain coordination
5. **Store Service**: Store operations

**Detailed Design**:
- **Catalog**: Massive product catalog
- **Inventory**: Store + online inventory sync
- **Orders**: Online and in-store orders
- **Supply Chain**: Vendor management, logistics
- **Fulfillment**: Store pickup, delivery

**Trade-offs**:
- **Inventory**: Real-time sync vs performance
- **Fulfillment**: Store vs online inventory
- **Supply Chain**: Centralized vs distributed

---

## 📝 Walmart Interview Tips

1. **Retail**: Understanding of retail domain
2. **Massive Scale**: Largest retailer globally
3. **Multi-Channel**: Online + stores coordination
4. **Supply Chain**: Complex supply chain systems
5. **Performance**: High-performance at scale

---

## 🔗 Related Resources

- [Walmart LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [E-commerce Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#1-design-an-e-commerce-platform-core-components)

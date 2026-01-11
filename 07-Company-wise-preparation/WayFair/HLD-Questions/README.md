# WayFair - High-Level Design Questions

WayFair-specific HLD questions focused on e-commerce and furniture/home goods marketplace.

## Common HLD Questions at WayFair

### 1. Design WayFair (E-commerce Marketplace)

**Problem Statement**: Design an e-commerce marketplace for furniture and home goods with product catalog, search, orders, and inventory management.

**Why This Question?**
- **Core Business**: E-commerce is WayFair's business
- **Scale**: Millions of products, orders
- **Complexity**: Large catalog, inventory management

**Requirements**:
- Product catalog and search
- Order management
- Inventory management
- Multi-warehouse fulfillment
- Handle millions of products

**Scale Estimation**:
- **Products**: 20M+ products
- **Orders**: Millions per day
- **Warehouses**: Multiple warehouses
- **QPS**: 50K+ requests/second
- **Storage**: Petabytes of data

**High-Level Design**:
```
Customers → API Gateway → Services → Databases
                ↓
          Product Service
                ↓
          Order Service
                ↓
          Inventory Service
                ↓
          Fulfillment Service
```

**Key Components**:
1. **Product Service**: Catalog, search
2. **Order Service**: Order management
3. **Inventory Service**: Stock management
4. **Fulfillment Service**: Warehouse operations
5. **Search Service**: Product search

**Detailed Design**:
- **Catalog**: Large product catalog, variants
- **Search**: Product search, filters
- **Orders**: Order processing, fulfillment
- **Inventory**: Multi-warehouse inventory
- **Fulfillment**: Warehouse coordination

**Trade-offs**:
- **Inventory**: Real-time vs eventual consistency
- **Search**: Faster search vs storage
- **Fulfillment**: Faster delivery vs cost

---

## 📝 WayFair Interview Tips

1. **E-commerce**: Understanding of e-commerce domain
2. **Inventory**: Complex inventory management
3. **Multi-Warehouse**: Warehouse coordination
4. **Search**: Product search and discovery
5. **Scale**: Large catalog, high order volume

---

## 🔗 Related Resources

- [WayFair LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [E-commerce Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#1-design-an-e-commerce-platform-core-components)

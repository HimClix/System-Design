# Meesho - High-Level Design Questions

Meesho-specific HLD questions focused on social commerce at scale.

## Common HLD Questions at Meesho

### 1. Design Meesho (Social Commerce Platform)

**Problem Statement**: Design a social commerce platform where resellers share products, customers purchase, and resellers earn commissions.

**Why This Question?**
- **Core Business**: Social commerce is Meesho's model
- **Scale**: Millions of resellers, products
- **Social**: Social sharing and selling

**Requirements**:
- Reseller registration and management
- Product catalog
- Social sharing
- Order processing
- Commission calculation
- Handle millions of users

**Scale Estimation**:
- **Users**: 100M+ users
- **Resellers**: Millions of resellers
- **Products**: Millions of products
- **Orders**: Millions per day
- **QPS**: 50K+ requests/second

**High-Level Design**:
```
Resellers/Customers → API Gateway → Services → Databases
                            ↓
                      Reseller Service
                            ↓
                      Product Service
                            ↓
                      Order Service
                            ↓
                      Commission Service
```

**Key Components**:
1. **Reseller Service**: Reseller management
2. **Product Service**: Product catalog
3. **Order Service**: Order processing
4. **Commission Service**: Commission calculation
5. **Sharing Service**: Social sharing

**Detailed Design**:
- **Resellers**: Registration, onboarding
- **Products**: Catalog, sharing links
- **Orders**: Order attribution, processing
- **Commissions**: Calculation, payouts
- **Sharing**: Social sharing, tracking

**Trade-offs**:
- **Commission**: Higher commission vs margins
- **Sharing**: More sharing vs attribution complexity
- **Scale**: More resellers vs infrastructure

---

## 📝 Meesho Interview Tips

1. **Social Commerce**: Understanding of social commerce model
2. **Reseller Model**: Commission, attribution
3. **Social Features**: Sharing, social network
4. **Scale**: Millions of resellers, products
5. **Indian Market**: Understanding of Indian market

---

## 🔗 Related Resources

- [Meesho LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [E-commerce Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#1-design-an-e-commerce-platform-core-components)

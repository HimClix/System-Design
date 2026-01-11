# Meesho - Low-Level Design Questions

Meesho-specific LLD questions focused on social commerce and reseller platform.

## Common LLD Questions at Meesho

### 1. Design Meesho Reseller System

**Problem Statement**: Design a system that allows users to become resellers, share products, and earn commissions on sales.

**Why This Question?**
- **Core Feature**: Reseller model is Meesho's business
- **Social Commerce**: Social sharing and selling
- **Commission**: Commission calculation

**Key Design Patterns**:
- **State Pattern**: Reseller states
- **Observer Pattern**: Commission updates
- **Strategy Pattern**: Different commission structures

**Key Entities**:
- `Reseller`: User reseller
- `Product`: Product being resold
- `Order`: Customer order
- `Commission`: Reseller commission
- `Share`: Product sharing

**Approach**:
1. Model reseller and product entities
2. Product sharing mechanism
3. Order tracking and attribution
4. Commission calculation
5. Payout management

**Edge Cases**:
- Multiple resellers sharing same product
- Order attribution
- Commission disputes
- Reseller deactivation
- Payout processing

---

## 📝 Meesho Interview Tips

1. **Social Commerce**: Understanding of social commerce model
2. **Reseller Model**: Commission, attribution
3. **Social Sharing**: Product sharing, social features
4. **Scale**: Millions of resellers, products
5. **Indian Market**: Understanding of Indian market

---

## 🔗 Related Resources

- [Meesho HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [E-commerce Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#1-design-an-e-commerce-platform-core-components)

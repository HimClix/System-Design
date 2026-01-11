# Razorpay - Low-Level Design Questions

Razorpay-specific LLD questions focused on Indian payment systems and UPI.

## Common LLD Questions at Razorpay

### 1. Design Razorpay Payment Gateway

**Problem Statement**: Design a payment gateway that supports multiple payment methods (UPI, cards, netbanking, wallets) with Indian payment ecosystem integration.

**Why This Question?**
- **Core Product**: Payment gateway is Razorpay's main product
- **Indian Context**: UPI, Indian banking systems
- **Multiple Methods**: Cards, UPI, netbanking, wallets

**Key Design Patterns**:
- **Strategy Pattern**: Different payment methods
- **Adapter Pattern**: Integrating with banks/UPI
- **Command Pattern**: Payment operations

**Key Entities**:
- `Payment`: Payment transaction
- `PaymentMethod`: UPI, Card, Netbanking, Wallet
- `Bank`: Bank integration
- `UPIProvider`: UPI service provider
- `Transaction`: Payment transaction

**Approach**:
1. Model payment and payment methods
2. Integrate with UPI (NPCI)
3. Integrate with banks
4. Handle payment processing
5. Support Indian payment methods

**Edge Cases**:
- UPI timeout
- Bank integration failures
- Payment method unavailability
- Refund processing
- Compliance (RBI regulations)

---

### 2. Design Razorpay Subscription System

**Problem Statement**: Design a subscription system with Indian payment methods, handling recurring payments, plan management, and compliance.

**Why This Question?**
- **Razorpay Feature**: Subscriptions are key feature
- **Indian Context**: Recurring payments in India
- **Compliance**: RBI regulations for recurring payments

**Key Design Patterns**:
- **State Pattern**: Subscription states
- **Observer Pattern**: Subscription events
- **Strategy Pattern**: Different billing cycles

**Key Entities**:
- `Subscription`: User subscription
- `Plan`: Subscription plan
- `Mandate`: Recurring payment mandate (eMandate)
- `Invoice`: Billing invoice
- `PaymentMethod`: Payment method on file

**Approach**:
1. Model subscription and plan
2. Handle eMandate (RBI mandate)
3. Recurring billing logic
4. Plan management
5. Compliance with RBI regulations

**Edge Cases**:
- Mandate registration failures
- Payment failure during billing
- Mandate expiry
- RBI compliance requirements

---

## 📝 Razorpay Interview Tips

1. **Indian Payment Ecosystem**: UPI, NPCI, banks
2. **Compliance**: RBI regulations, eMandate
3. **Payment Methods**: Cards, UPI, netbanking, wallets
4. **Reliability**: Financial transactions must be reliable
5. **Scale**: Millions of transactions

---

## 🔗 Related Resources

- [Razorpay HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Payment Systems](../../../01-LLD-Questions/Behavioral-Patterns/Questions.md#3-design-a-payment-processing-system-strategy-pattern)

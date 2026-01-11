# Stripe - Low-Level Design Questions

Stripe-specific LLD questions focused on payment processing and financial systems.

## Common LLD Questions at Stripe

### 1. Design Stripe Payment Processing System

**Problem Statement**: Design a payment processing system that handles credit card payments, supports multiple payment methods, and ensures transaction reliability.

**Why This Question?**
- **Core Stripe Product**: Payment processing is Stripe's main product
- **Reliability**: Financial transactions must be reliable
- **Compliance**: PCI-DSS compliance required

**Key Design Patterns**:
- **Strategy Pattern**: Different payment methods
- **Command Pattern**: Transaction operations
- **Observer Pattern**: Payment status notifications

**Key Entities**:
- `Payment`: Payment transaction
- `PaymentMethod`: Credit card, bank account, etc.
- `Transaction`: Financial transaction
- `Refund`: Refund operation
- `Charge`: Payment charge

**Approach**:
1. Model payment and transaction entities
2. Support multiple payment methods
3. Handle payment processing
4. Implement idempotency
5. Error handling and retries

**Edge Cases**:
- Payment failures
- Duplicate payments
- Network timeouts
- Partial refunds
- Chargebacks

---

### 2. Design Stripe Subscription Management

**Problem Statement**: Design a subscription system that handles recurring payments, plan changes, and subscription lifecycle management.

**Why This Question?**
- **Stripe Feature**: Subscriptions are key feature
- **Recurring**: Recurring payment logic
- **State Management**: Subscription states

**Key Design Patterns**:
- **State Pattern**: Subscription states
- **Observer Pattern**: Subscription events
- **Strategy Pattern**: Different billing cycles

**Key Entities**:
- `Subscription`: User subscription
- `Plan`: Subscription plan
- `Invoice`: Billing invoice
- `BillingCycle`: Recurring billing
- `PaymentMethod`: Payment method on file

**Approach**:
1. Model subscription and plan
2. Handle subscription creation
3. Recurring billing logic
4. Plan upgrades/downgrades
5. Subscription cancellation

**Edge Cases**:
- Payment failure during billing
- Plan changes mid-cycle
- Proration calculations
- Subscription renewal
- Cancellation and reactivation

---

### 3. Design Stripe Fraud Detection System

**Problem Statement**: Design a fraud detection system that identifies suspicious transactions and prevents fraudulent payments.

**Why This Question?**
- **Critical Feature**: Fraud prevention is essential
- **ML/AI**: Machine learning for detection
- **Real-Time**: Real-time fraud detection

**Key Design Patterns**:
- **Strategy Pattern**: Different fraud detection rules
- **Observer Pattern**: Fraud alerts
- **Chain of Responsibility**: Fraud check chain

**Key Entities**:
- `Transaction`: Payment transaction
- `FraudRule`: Fraud detection rule
- `FraudScore`: Risk score
- `Alert`: Fraud alert
- `UserBehavior`: User behavior patterns

**Approach**:
1. Collect transaction data
2. Apply fraud detection rules
3. Calculate risk scores
4. ML-based detection
5. Block or flag suspicious transactions

**Edge Cases**:
- False positives
- False negatives
- Real-time detection latency
- Rule conflicts
- Adaptive learning

---

## 📝 Stripe Interview Tips

1. **Financial Systems**: Transaction reliability critical
2. **Idempotency**: Prevent duplicate charges
3. **Compliance**: PCI-DSS, financial regulations
4. **Error Handling**: Robust error handling
5. **Security**: Security is paramount

---

## 🔗 Related Resources

- [Stripe HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Payment Systems](../../../01-LLD-Questions/Behavioral-Patterns/Questions.md#3-design-a-payment-processing-system-strategy-pattern)

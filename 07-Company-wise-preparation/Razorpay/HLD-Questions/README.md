# Razorpay - High-Level Design Questions

Razorpay-specific HLD questions focused on Indian payment infrastructure.

## Common HLD Questions at Razorpay

### 1. Design Razorpay (Payment Infrastructure for India)

**Problem Statement**: Design a payment infrastructure that processes millions of transactions daily, supports Indian payment methods (UPI, cards, netbanking), and ensures compliance with RBI regulations.

**Why This Question?**
- **Core Business**: Payment processing is Razorpay's business
- **Indian Context**: UPI, Indian banking ecosystem
- **Scale**: Millions of transactions
- **Compliance**: RBI regulations

**Requirements**:
- Support UPI, cards, netbanking, wallets
- Process millions of transactions/day
- RBI compliance (eMandate, etc.)
- High availability (99.9%+)
- Fraud detection
- Handle millions of merchants

**Scale Estimation**:
- **Transactions**: Millions per day
- **Merchants**: Millions of merchants
- **QPS**: 10K+ transactions/second
- **UPI Transactions**: Majority of volume
- **Storage**: Petabytes of transaction data

**High-Level Design**:
```
Merchants → API Gateway → Payment Service → Payment Processors
                              ↓
                        UPI Integration (NPCI)
                              ↓
                        Bank Integrations
                              ↓
                        Fraud Detection
                              ↓
                        Compliance Service
```

**Key Components**:
1. **API Gateway**: Razorpay API
2. **Payment Service**: Payment processing
3. **UPI Service**: UPI integration (NPCI)
4. **Bank Service**: Bank integrations
5. **Fraud Detection**: Fraud prevention
6. **Compliance Service**: RBI compliance

**Detailed Design**:
- **UPI**: NPCI integration, UPI IDs
- **Cards**: Card networks, tokenization
- **Netbanking**: Bank integrations
- **Wallets**: Wallet providers
- **Compliance**: eMandate, KYC, reporting
- **Fraud**: Real-time detection, ML models

**Trade-offs**:
- **Payment Methods**: More methods vs complexity
- **Compliance**: Stricter compliance vs speed
- **UPI vs Cards**: UPI (faster) vs Cards (higher fees)

---

## 📝 Razorpay Interview Tips

1. **Indian Payment Ecosystem**: Deep understanding of UPI, NPCI
2. **Compliance**: RBI regulations, eMandate
3. **Payment Methods**: Cards, UPI, netbanking, wallets
4. **Reliability**: Financial transactions must be reliable
5. **Scale**: Millions of transactions

---

## 🔗 Related Resources

- [Razorpay LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Payment Systems](../../../01-LLD-Questions/Behavioral-Patterns/Questions.md#3-design-a-payment-processing-system-strategy-pattern)

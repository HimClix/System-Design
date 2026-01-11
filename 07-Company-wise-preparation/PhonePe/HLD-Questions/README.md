# PhonePe - High-Level Design Questions

PhonePe-specific HLD questions focused on payment infrastructure in India.

## Common HLD Questions at PhonePe

### 1. Design PhonePe (Payment Platform)

**Problem Statement**: Design a payment platform that processes UPI transactions, handles wallet operations, and supports bill payments for millions of users.

**Why This Question?**
- **Core Business**: Payments is PhonePe's business
- **Indian Context**: UPI, Indian payment ecosystem
- **Scale**: Millions of transactions daily

**Requirements**:
- UPI payment processing
- Wallet management
- Bill payments
- Merchant payments
- Handle millions of users

**Scale Estimation**:
- **Users**: 500M+ users
- **Transactions**: Billions per month
- **UPI Transactions**: Majority of volume
- **QPS**: 10K+ transactions/second
- **Storage**: Petabytes of transaction data

**High-Level Design**:
```
Users → API Gateway → Payment Service → UPI (NPCI)
                            ↓
                      Wallet Service
                            ↓
                      Bill Payment Service
                            ↓
                      Merchant Service
```

**Key Components**:
1. **Payment Service**: UPI payment processing
2. **Wallet Service**: Wallet management
3. **Bill Payment Service**: Bill payments
4. **Merchant Service**: Merchant payments
5. **Transaction Service**: Transaction management

**Detailed Design**:
- **UPI**: NPCI integration, UPI IDs
- **Wallet**: Wallet balance, transactions
- **Bills**: Biller integration, payments
- **Merchants**: Merchant onboarding, payments
- **Compliance**: RBI regulations, KYC

**Trade-offs**:
- **UPI vs Wallet**: UPI (faster) vs Wallet (convenience)
- **Compliance**: Stricter compliance vs speed
- **Reliability**: More checks vs performance

---

## 📝 PhonePe Interview Tips

1. **UPI**: Deep understanding of UPI, NPCI
2. **Indian Payment Ecosystem**: Cards, UPI, wallets
3. **Compliance**: RBI regulations, KYC
4. **Reliability**: Financial systems must be reliable
5. **Scale**: Millions of transactions

---

## 🔗 Related Resources

- [PhonePe LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Payment Systems](../../../01-LLD-Questions/Behavioral-Patterns/Questions.md#3-design-a-payment-processing-system-strategy-pattern)

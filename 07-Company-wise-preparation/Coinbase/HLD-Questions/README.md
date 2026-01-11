# Coinbase - High-Level Design Questions

Coinbase-specific HLD questions focused on cryptocurrency exchange at scale.

## Common HLD Questions at Coinbase

### 1. Design Coinbase (Cryptocurrency Exchange)

**Problem Statement**: Design a cryptocurrency exchange that handles trading, wallet management, and real-time price updates for millions of users.

**Why This Question?**
- **Core Business**: Exchange is Coinbase's business
- **Scale**: Millions of users, billions in volume
- **Security**: Security is paramount

**Requirements**:
- User registration and KYC
- Cryptocurrency trading
- Wallet management
- Real-time price updates
- High security
- Handle millions of users

**Scale Estimation**:
- **Users**: 100M+ users
- **Trades**: Millions per day
- **Volume**: Billions of dollars
- **QPS**: 10K+ requests/second
- **Storage**: Petabytes of data

**High-Level Design**:
```
Users → API Gateway → Services → Databases
              ↓
        Trading Service
              ↓
        Wallet Service
              ↓
        Price Service
              ↓
        Security Service
```

**Key Components**:
1. **Trading Service**: Order matching, execution
2. **Wallet Service**: Wallet management
3. **Price Service**: Real-time price feeds
4. **Security Service**: Authentication, encryption
5. **Blockchain Service**: Blockchain interactions

**Detailed Design**:
- **Trading**: Order book, matching engine
- **Wallets**: Hot wallets, cold storage
- **Prices**: Real-time feeds, aggregation
- **Security**: Multi-factor auth, encryption
- **Blockchain**: Node management, transaction processing

**Trade-offs**:
- **Security vs Usability**: More security vs ease of use
- **Hot vs Cold Wallets**: Hot (faster) vs Cold (more secure)
- **Latency**: Lower latency vs security checks

---

## 📝 Coinbase Interview Tips

1. **Cryptocurrency**: Deep understanding of blockchain
2. **Financial Systems**: Transaction reliability
3. **Security**: Private keys, encryption, compliance
4. **Real-Time**: Real-time price updates, trading
5. **Compliance**: Financial regulations, KYC

---

## 🔗 Related Resources

- [Coinbase LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Financial Systems](../../../01-LLD-Questions/Behavioral-Patterns/Questions.md#3-design-a-payment-processing-system-strategy-pattern)

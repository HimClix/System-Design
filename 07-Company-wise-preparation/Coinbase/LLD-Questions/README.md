# Coinbase - Low-Level Design Questions

Coinbase-specific LLD questions focused on cryptocurrency and financial systems.

## Common LLD Questions at Coinbase

### 1. Design Coinbase Trading System

**Problem Statement**: Design a cryptocurrency trading system that handles buy/sell orders, order matching, and real-time price updates.

**Why This Question?**
- **Core Product**: Trading is Coinbase's main product
- **Real-Time**: Real-time price updates
- **Financial**: Transaction reliability critical

**Key Design Patterns**:
- **Strategy Pattern**: Different order types (market, limit)
- **Observer Pattern**: Price updates
- **Command Pattern**: Trade operations

**Key Entities**:
- `Order`: Trading order
- `OrderType`: Market, Limit, Stop orders
- `Trade`: Executed trade
- `Price`: Real-time price
- `Portfolio`: User portfolio

**Approach**:
1. Model order and trade entities
2. Order matching engine
3. Real-time price updates
4. Portfolio management
5. Transaction processing

**Edge Cases**:
- Insufficient balance
- Price changes during order
- Order cancellation
- Market volatility
- Concurrent orders

---

### 2. Design Coinbase Wallet System

**Problem Statement**: Design a cryptocurrency wallet system that stores private keys securely and handles transactions.

**Why This Question?**
- **Core Feature**: Wallets are essential
- **Security**: Private key security critical
- **Transactions**: Blockchain transactions

**Key Design Patterns**:
- **Strategy Pattern**: Different cryptocurrencies
- **Command Pattern**: Transaction operations
- **Observer Pattern**: Transaction confirmations

**Key Entities**:
- `Wallet`: Cryptocurrency wallet
- `PrivateKey`: Wallet private key (encrypted)
- `Transaction`: Blockchain transaction
- `Address`: Wallet address
- `Balance`: Wallet balance

**Approach**:
1. Model wallet and transaction entities
2. Private key encryption and storage
3. Transaction creation and signing
4. Blockchain interaction
5. Balance tracking

**Edge Cases**:
- Private key loss
- Transaction failures
- Network congestion
- Double spending prevention
- Security breaches

---

## 📝 Coinbase Interview Tips

1. **Cryptocurrency**: Understanding of blockchain, crypto
2. **Financial Systems**: Transaction reliability
3. **Security**: Private key security, encryption
4. **Real-Time**: Real-time price updates
5. **Compliance**: Financial regulations

---

## 🔗 Related Resources

- [Coinbase HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Financial Systems](../../../01-LLD-Questions/Behavioral-Patterns/Questions.md#3-design-a-payment-processing-system-strategy-pattern)

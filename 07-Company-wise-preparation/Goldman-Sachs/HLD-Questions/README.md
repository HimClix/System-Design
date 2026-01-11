# Goldman Sachs - High-Level Design Questions

Goldman Sachs-specific HLD questions focused on financial systems and trading infrastructure.

## Common HLD Questions at Goldman Sachs

### 1. Design Goldman Sachs Trading Platform

**Problem Statement**: Design a trading platform that handles millions of trades per day with low latency and high reliability.

**Why This Question?**
- **Core Business**: Trading is Goldman Sachs' main business
- **Low Latency**: Microsecond-level latency critical
- **Reliability**: Financial systems must be highly reliable

**Requirements**:
- Order placement and execution
- Real-time market data
- Risk management
- High availability (99.99%+)
- Low latency (< 1ms)
- Handle millions of trades/day

**Scale Estimation**:
- **Trades**: Millions per day
- **Orders**: Billions per day
- **Latency**: < 1ms
- **QPS**: 100K+ orders/second
- **Data**: Petabytes of trade data

**High-Level Design**:
```
Traders → API Gateway → Order Service → Matching Engine → Execution
                            ↓
                      Market Data Service
                            ↓
                      Risk Management
                            ↓
                      Settlement Service
```

**Key Components**:
1. **Order Service**: Order placement and management
2. **Matching Engine**: Order matching and execution
3. **Market Data Service**: Real-time market data
4. **Risk Management**: Risk checks and limits
5. **Settlement Service**: Trade settlement

**Detailed Design**:
- **Orders**: Order book, matching algorithms
- **Latency**: In-memory processing, optimized algorithms
- **Risk**: Real-time risk checks, position limits
- **Data**: Time-series data, real-time streaming
- **Reliability**: Redundancy, failover mechanisms

**Trade-offs**:
- **Latency vs Reliability**: Lower latency vs more checks
- **Consistency vs Performance**: Strong consistency vs speed
- **Risk vs Speed**: More risk checks vs faster execution

---

## 📝 Goldman Sachs Interview Tips

1. **Financial Systems**: Deep understanding of trading, markets
2. **Low Latency**: Microsecond-level optimizations
3. **Reliability**: High availability, fault tolerance
4. **Risk Management**: Understanding of risk systems
5. **Compliance**: Financial regulations and compliance

---

## 🔗 Related Resources

- [Goldman Sachs LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Financial Systems](../../../01-LLD-Questions/Behavioral-Patterns/Questions.md#3-design-a-payment-processing-system-strategy-pattern)

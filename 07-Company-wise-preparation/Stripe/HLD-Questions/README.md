# Stripe - High-Level Design Questions

Stripe-specific HLD questions focused on payment infrastructure at scale.

## Common HLD Questions at Stripe

### 1. Design Stripe (Payment Infrastructure)

**Problem Statement**: Design a payment infrastructure that processes billions of dollars in transactions, supports multiple payment methods, and ensures high reliability and security.

**Why This Question?**
- **Core Business**: Payment processing is Stripe's business
- **Scale**: Billions in transaction volume
- **Reliability**: Financial systems must be highly reliable

**Requirements**:
- Process payments (credit cards, bank transfers)
- Support multiple payment methods
- Fraud detection
- High availability (99.99%+)
- PCI-DSS compliance
- Handle millions of transactions/day

**Scale Estimation**:
- **Transactions**: Millions per day
- **Volume**: Billions of dollars
- **QPS**: 10K+ transactions/second
- **Merchants**: Millions of merchants
- **Storage**: Petabytes of transaction data

**High-Level Design**:
```
Merchants → API Gateway → Payment Service → Payment Processors
                              ↓
                        Fraud Detection
                              ↓
                        Transaction Storage
                              ↓
                        Reconciliation Service
```

**Key Components**:
1. **API Gateway**: Stripe API endpoints
2. **Payment Service**: Payment processing
3. **Payment Processors**: Bank networks, card networks
4. **Fraud Detection**: ML-based fraud detection
5. **Transaction Storage**: Transaction database
6. **Reconciliation**: Financial reconciliation

**Detailed Design**:
- **API**: RESTful API, idempotency keys
- **Payments**: Multiple payment methods, retries
- **Fraud**: Real-time detection, ML models
- **Storage**: Transaction database, audit logs
- **Reconciliation**: Daily reconciliation, reporting
- **Compliance**: PCI-DSS, data encryption

**Trade-offs**:
- **Latency vs Reliability**: Faster vs more reliable
- **Fraud Detection**: More checks vs user experience
- **Storage**: More data vs cost

---

### 2. Design Stripe API Gateway

**Problem Statement**: Design an API gateway that handles millions of API requests, implements rate limiting, authentication, and routing.

**Why This Question?**
- **Core Infrastructure**: API is Stripe's interface
- **Scale**: Millions of API calls
- **Security**: Authentication, authorization

**Requirements**:
- Handle millions of requests/second
- Rate limiting per API key
- Authentication and authorization
- Request routing
- Low latency (< 50ms)

**Scale Estimation**:
- **Requests**: Millions per second
- **API Keys**: Millions of keys
- **Endpoints**: Hundreds of endpoints
- **QPS**: 1M+ requests/second

**High-Level Design**:
```
Clients → Load Balancer → API Gateway → Services
                ↓
          Rate Limiter
                ↓
          Auth Service
                ↓
          Request Router
```

**Key Components**:
1. **Load Balancer**: Distribute requests
2. **Rate Limiter**: Per-key rate limiting
3. **Auth Service**: API key validation
4. **Router**: Route to appropriate service
5. **Cache**: Response caching

**Detailed Design**:
- **Rate Limiting**: Token bucket, sliding window
- **Authentication**: API key validation, OAuth
- **Routing**: Service discovery, load balancing
- **Caching**: Cache responses, invalidate on updates
- **Monitoring**: Request metrics, error tracking

**Trade-offs**:
- **Rate Limiting**: Stricter limits vs flexibility
- **Caching**: More cache vs freshness
- **Latency**: Lower latency vs more features

---

### 3. Design a Credit Card Processing System

**Problem Statement**: Design a credit card processing system that handles payment authorization, capture, and settlement securely and reliably.

**Why This Question?**
- **Stripe Question**: Core Stripe functionality
- **Very Hard**: Complex financial system
- **Security**: PCI-DSS compliance critical

**Requirements**:
- Process credit card payments
- Authorization and capture
- Fraud detection
- PCI-DSS compliance
- Handle millions of transactions

**Scale Estimation**:
- **Transactions**: Millions per day
- **Authorization**: Millions per day
- **Latency**: < 1 second for authorization
- **Storage**: Petabytes of transaction data

**High-Level Design**:
```
Merchant → Payment API → Authorization Service → Card Networks
                            ↓
                      Fraud Detection
                            ↓
                      Capture Service
                            ↓
                      Settlement Service
```

**Key Components**:
1. **Authorization Service**: Authorize payments
2. **Fraud Detection**: Real-time fraud checks
3. **Capture Service**: Capture authorized payments
4. **Settlement Service**: Settlement with card networks
5. **Compliance Service**: PCI-DSS compliance

**Detailed Design**:
- **Authorization**: Card network integration
- **Fraud**: ML-based fraud detection
- **Capture**: Batch and real-time capture
- **Settlement**: Daily settlement batches
- **Security**: Encryption, tokenization, PCI-DSS

**Trade-offs**:
- **Latency vs Security**: Faster vs more security checks
- **Fraud Detection**: More checks vs false positives
- **Compliance**: Stricter compliance vs flexibility

---

## 📝 Stripe Interview Tips

1. **Financial Systems**: Transaction reliability critical
2. **Idempotency**: Essential for payments
3. **Security**: PCI-DSS, encryption
4. **Error Handling**: Robust error handling
5. **Compliance**: Financial regulations
---

## 🔗 Related Resources

- [Stripe LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Payment Systems](../../../01-LLD-Questions/Behavioral-Patterns/Questions.md#3-design-a-payment-processing-system-strategy-pattern)
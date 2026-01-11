# Goldman Sachs - Low-Level Design Questions

Goldman Sachs-specific LLD questions focused on financial systems and trading platforms.

## Common LLD Questions at Goldman Sachs

### 1. Design a Parking Lot

**Problem Statement**: Design a parking lot system that can handle multiple levels, different vehicle sizes, and payment processing.

**Why This Question?**
- **Common Question**: Frequently asked at Goldman Sachs
- **Multi-Threading**: Often asked with multi-threading requirements
- **Design Patterns**: Strategy pattern for pricing

**Key Design Patterns**:
- **Strategy Pattern**: Different pricing strategies
- **State Pattern**: Parking spot states

**Key Entities**:
- `ParkingLot`: Main parking lot
- `Level`: Parking level
- `ParkingSpot`: Individual spot
- `Vehicle`: Vehicle types (Motorcycle, Car, Bus)
- `Ticket`: Parking ticket

**Approach**:
1. Model parking lot hierarchy
2. Handle different vehicle sizes
3. Implement parking/unparking logic
4. Calculate fees based on duration
5. Handle multi-threading scenarios

**Edge Cases**:
- Parking lot full
- Invalid vehicle size
- Concurrent parking attempts
- Payment processing
- Ticket validation

---

### 2. Design a rate limiter

**Problem Statement**: Design a rate limiter that restricts the number of requests per user/IP within a time window.

**Why This Question?**
- **Financial Systems**: Rate limiting critical for APIs
- **Security**: Prevent abuse and DDoS
- **Distributed**: Must work across servers

**Key Design Patterns**:
- **Strategy Pattern**: Different rate limiting algorithms
- **Singleton Pattern**: Rate limiter instance

**Key Entities**:
- `RateLimiter`: Main rate limiter
- `RateLimitRule`: Rate limit configuration
- `Counter`: Request counter
- `TimeWindow`: Time window for counting

**Approach**:
1. Implement rate limiting algorithm (token bucket, sliding window)
2. Track requests per user/IP
3. Distributed rate limiting
4. Handle edge cases
5. Performance optimization

**Edge Cases**:
- Burst traffic
- Distributed consistency
- Rate limit reset timing
- Concurrent requests
- Memory constraints

---

## 📝 Goldman Sachs Interview Tips

1. **Financial Systems**: Deep understanding of financial domain
2. **Concurrency**: Multi-threading and synchronization
3. **Performance**: Low latency critical
4. **Security**: Security and compliance important
5. **Distributed Systems**: Understanding of distributed systems

---

## 🔗 Related Resources

- [Goldman Sachs HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)

# Cloudflare - Low-Level Design Questions

Cloudflare-specific LLD questions focused on CDN, security, and edge computing.

## Common LLD Questions at Cloudflare

### 1. Design Cloudflare Rate Limiter

**Problem Statement**: Design a distributed rate limiter that protects websites from DDoS attacks and abuse across Cloudflare's global network.

**Why This Question?**
- **Core Feature**: Rate limiting is essential
- **Distributed**: Global edge network
- **Security**: DDoS protection

**Key Design Patterns**:
- **Strategy Pattern**: Different rate limiting algorithms
- **Singleton Pattern**: Rate limiter per edge
- **Observer Pattern**: Attack detection

**Key Entities**:
- `RateLimiter`: Rate limiting service
- `Rule`: Rate limit rule
- `Counter`: Request counter
- `IPAddress`: Client IP
- `Threshold`: Rate limit threshold

**Approach**:
1. Track requests per IP/endpoint
2. Implement rate limiting algorithm
3. Distributed coordination
4. Attack detection
5. Automatic mitigation

**Edge Cases**:
- Distributed rate limiting consistency
- IP spoofing
- Legitimate traffic vs attacks
- Rate limit bypass attempts
- Edge server coordination

---

## 📝 Cloudflare Interview Tips

1. **CDN**: Content delivery networks
2. **Security**: DDoS protection, WAF
3. **Edge Computing**: Edge network
4. **Distributed Systems**: Global edge network
5. **Performance**: Low latency, high throughput

---

## 🔗 Related Resources

- [Cloudflare HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Rate Limiting](../../../01-LLD-Questions/Real-World-Systems/Questions.md#5-design-a-rate-limiter)

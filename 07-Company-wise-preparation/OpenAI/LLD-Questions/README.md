# OpenAI - Low-Level Design Questions

OpenAI-specific LLD questions focused on AI/ML infrastructure and model serving.

## Common LLD Questions at OpenAI

### 1. Design OpenAI Model Serving System

**Problem Statement**: Design a system that serves AI models (like GPT) with low latency, high throughput, and handles millions of requests.

**Why This Question?**
- **Core Product**: Model serving is OpenAI's infrastructure
- **Performance**: Low latency critical
- **Scale**: Millions of requests

**Key Design Patterns**:
- **Strategy Pattern**: Different model types
- **Observer Pattern**: Model performance monitoring
- **Factory Pattern**: Creating model instances

**Key Entities**:
- `Model`: AI model (GPT, etc.)
- `Request`: Inference request
- `Response`: Model response
- `ModelInstance`: Model serving instance
- `LoadBalancer`: Request distribution

**Approach**:
1. Model loading and initialization
2. Request batching
3. Load balancing across instances
4. Response streaming
5. Performance monitoring

**Edge Cases**:
- Model loading failures
- Request timeout
- High latency requests
- Model version updates
- Resource constraints

---

### 2. Design OpenAI API Rate Limiter

**Problem Statement**: Design a rate limiting system for OpenAI API that limits requests per user/tier with different limits.

**Why This Question?**
- **API Protection**: Rate limiting is essential
- **Tiered Access**: Different limits per tier
- **Distributed**: Rate limiting across servers

**Key Design Patterns**:
- **Strategy Pattern**: Different rate limiting algorithms
- **Singleton Pattern**: Rate limiter instance
- **Factory Pattern**: Creating limiters per tier

**Key Entities**:
- `RateLimiter`: Rate limiting service
- `User`: API user
- `Tier`: User tier (free, paid, enterprise)
- `RateLimitRule`: Rate limit configuration
- `Counter`: Request counter

**Approach**:
1. Track requests per user
2. Implement rate limiting algorithm (token bucket, sliding window)
3. Support different tiers
4. Distributed rate limiting
5. Return rate limit headers

**Edge Cases**:
- Distributed rate limiting consistency
- Burst traffic
- Rate limit reset timing
- Tier upgrades/downgrades
- Concurrent requests

---

## 📝 OpenAI Interview Tips

1. **ML Infrastructure**: Model serving, inference
2. **Performance**: Low latency, high throughput
3. **Scale**: Millions of requests
4. **GPU**: GPU orchestration and management
5. **API Design**: RESTful API, streaming

---

## 🔗 Related Resources

- [OpenAI HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Rate Limiting](../../../01-LLD-Questions/Real-World-Systems/Questions.md#5-design-a-rate-limiter)

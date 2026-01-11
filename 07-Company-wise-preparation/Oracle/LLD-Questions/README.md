# Oracle - Low-Level Design Questions

Oracle-specific LLD questions focused on database systems and enterprise software.

## Common LLD Questions at Oracle

### 1. Design a Simple Elevator System - Multiple Lifts

**Problem Statement**: Design an elevator system with multiple elevators, request handling, and optimal scheduling.

**Why This Question?**
- **Oracle Question**: Asked in interviews
- **State Management**: Complex state transitions
- **Scheduling**: Optimal elevator scheduling

**Key Design Patterns**:
- **State Pattern**: Elevator states
- **Strategy Pattern**: Scheduling algorithms
- **Observer Pattern**: Request notifications

**Key Entities**:
- `ElevatorSystem`: Main system
- `Elevator`: Individual elevator
- `Request`: Elevator request
- `Floor`: Building floor
- `Scheduler`: Request scheduler

**Approach**:
1. Model elevator system
2. Request handling
3. Scheduling algorithm
4. State management
5. Multi-elevator coordination

**Edge Cases**:
- Multiple concurrent requests
- Elevator breakdown
- Optimal scheduling
- Request prioritization
- Edge floor handling

---

### 2. Design a rate limiter

**Problem Statement**: Design a rate limiter that restricts the number of requests per user/IP within a time window.

**Why This Question?**
- **Database Systems**: Rate limiting for database connections
- **API Protection**: Prevent abuse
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
1. Implement rate limiting algorithm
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

## 📝 Oracle Interview Tips

1. **Database Systems**: Deep understanding of databases
2. **Enterprise Software**: Understanding of enterprise systems
3. **Performance**: Query optimization, indexing
4. **Concurrency**: Transaction management
5. **Scalability**: Database scaling strategies

---

## 🔗 Related Resources

- [Oracle HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)

# PhonePe - Low-Level Design Questions

PhonePe-specific LLD questions focused on payment systems and fintech.

## Common LLD Questions at PhonePe

### 1. Design a customer issue resolution system - Multi-Threaded

**Problem Statement**: Design a customer support system that handles customer issues with multiple agents and thread-safe operations.

**Why This Question?**
- **PhonePe Question**: Asked in interviews
- **Customer Support**: Critical for payment apps
- **Multi-Threading**: Concurrent issue handling

**Key Design Patterns**:
- **Strategy Pattern**: Different resolution strategies
- **State Pattern**: Issue states
- **Observer Pattern**: Issue updates

**Key Entities**:
- `Issue`: Customer issue
- `Agent`: Support agent
- `Resolution`: Issue resolution
- `Queue`: Issue queue
- `Priority`: Issue priority

**Approach**:
1. Model issue and agent entities
2. Issue queue management
3. Agent assignment
4. Thread-safe operations
5. Resolution tracking

**Edge Cases**:
- Concurrent issue assignment
- Agent unavailability
- Issue escalation
- Priority handling
- Resolution conflicts

---

## 📝 PhonePe Interview Tips

1. **FinTech**: Understanding of payment systems
2. **UPI**: Deep knowledge of UPI (India)
3. **Payments**: Payment processing, transactions
4. **Scale**: Millions of transactions
5. **Reliability**: Financial systems must be reliable

---

## 🔗 Related Resources

- [PhonePe HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)

# Common Interview Patterns and Tips

## 🎯 LLD Interview Patterns

### Pattern 1: Entity Modeling
**When**: Problems involve real-world entities
**Approach**:
1. Identify nouns in problem → potential classes
2. Identify relationships (has-a, is-a)
3. Define attributes and methods
4. Apply appropriate design patterns

**Example**: Parking Lot → Vehicle, ParkingSpot, ParkingLot, Ticket

---

### Pattern 2: State Management
**When**: Entities have clear states and transitions
**Approach**:
1. Identify all possible states
2. Define state transitions
3. Use State pattern
4. Handle invalid transitions

**Example**: ATM, Vending Machine, Elevator

---

### Pattern 3: Algorithm Encapsulation
**When**: Multiple ways to do something
**Approach**:
1. Define strategy interface
2. Implement concrete strategies
3. Client selects strategy at runtime
4. Use Strategy pattern

**Example**: Payment methods, Sorting algorithms, Compression

---

### Pattern 4: Event-Driven Design
**When**: One entity needs to notify others
**Approach**:
1. Identify subject and observers
2. Use Observer pattern
3. Define notification mechanism
4. Handle subscription/unsubscription

**Example**: Stock alerts, News feed, Notifications

---

## 🎯 HLD Interview Patterns

### Pattern 1: Scale Estimation First
**Always start with**:
1. Calculate QPS (Queries Per Second)
2. Estimate storage requirements
3. Calculate bandwidth needs
4. Then design accordingly

---

### Pattern 2: Layered Architecture
**Common Layers**:
1. **Client Layer**: Mobile, Web apps
2. **API Gateway**: Routing, auth, rate limiting
3. **Application Layer**: Business logic services
4. **Data Layer**: Databases, caches
5. **Infrastructure**: CDN, Load balancers

---

### Pattern 3: Caching Strategy
**Multi-level Caching**:
1. **Client-side**: Browser cache
2. **CDN**: Edge caching
3. **Application Cache**: Redis, Memcached
4. **Database Cache**: Query result cache

**Cache Patterns**:
- Cache-aside
- Write-through
- Write-behind
- Refresh-ahead

---

### Pattern 4: Database Scaling
**Read Scaling**:
- Read replicas
- Master-slave replication
- Read from replicas, write to master

**Write Scaling**:
- Database sharding
- Partition by key (user_id, etc.)
- Consistent hashing

---

### Pattern 5: Load Distribution
**Load Balancing**:
- Round-robin
- Least connections
- Weighted round-robin
- Geographic routing

**Sharding**:
- Horizontal partitioning
- Vertical partitioning
- Consistent hashing

---

## 🎯 Machine Coding Patterns

### Pattern 1: Incremental Development
**Approach**:
1. Get basic version working
2. Add features one by one
3. Test after each feature
4. Refactor if time permits

---

### Pattern 2: Core First, Nice-to-Have Later
**Priority**:
1. Must-have features (core functionality)
2. Edge case handling
3. Nice-to-have features (if time)

---

### Pattern 3: Clean Code Structure
**Organization**:
- Separate models/entities
- Service layer for business logic
- Clear method names
- Handle errors gracefully

---

## 💡 Common Mistakes to Avoid

### LLD Mistakes
1. ❌ Over-engineering (too many patterns)
2. ❌ Under-designing (no patterns at all)
3. ❌ Ignoring edge cases
4. ❌ Poor class relationships
5. ❌ Not considering thread safety

### HLD Mistakes
1. ❌ Not estimating scale first
2. ❌ Over-complicating initial design
3. ❌ Ignoring single points of failure
4. ❌ Not discussing trade-offs
5. ❌ Forgetting about monitoring

### Machine Coding Mistakes
1. ❌ Starting to code without planning
2. ❌ Not testing as you go
3. ❌ Ignoring edge cases
4. ❌ Poor time management
5. ❌ Not communicating approach

---

## 🎯 Communication Tips

### During Interview
1. **Think Aloud**: Explain your thought process
2. **Ask Questions**: Clarify requirements
3. **Draw Diagrams**: Visual representation helps
4. **Discuss Trade-offs**: Show you understand alternatives
5. **Handle Feedback**: Incorporate interviewer suggestions

### Common Phrases
- "Let me clarify the requirements..."
- "I'm considering two approaches..."
- "The trade-off here is..."
- "To scale this, I would..."
- "If this component fails..."

---

## 📚 Quick Reference

### LLD Checklist
- [ ] Identified all entities
- [ ] Defined relationships
- [ ] Applied appropriate patterns
- [ ] Handled edge cases
- [ ] Considered thread safety
- [ ] Drew class diagram

### HLD Checklist
- [ ] Estimated scale (QPS, storage)
- [ ] Designed core components
- [ ] Addressed scalability
- [ ] Handled failures
- [ ] Discussed trade-offs
- [ ] Drew architecture diagram

### Machine Coding Checklist
- [ ] Understood requirements
- [ ] Planned structure (5-10 min)
- [ ] Implemented core features
- [ ] Added edge case handling
- [ ] Tested functionality
- [ ] Code is clean and readable

---

## 🔗 Related Resources

- [LLD Roadmap](../04-Study-Roadmap/LLD-Roadmap.md)
- [HLD Roadmap](../04-Study-Roadmap/HLD-Roadmap.md)
- [Design Patterns Overview](../01-LLD-Questions/Design-Patterns-Overview.md)

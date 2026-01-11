# High-Level Design (HLD) Study Roadmap

A comprehensive roadmap for mastering High-Level Design for SDE2 backend interviews.

## 📚 Phase 1: Fundamentals (Week 1-2)

### 1.1 System Design Basics

**Topics:**
- What is System Design?
- Functional vs Non-Functional Requirements
- Scale Estimation (QPS, Storage, Bandwidth)
- Back-of-envelope calculations

**Resources:**
- [HLD Fundamentals](./HLD-Fundamentals.md)
- "Designing Data-Intensive Applications" book

**Practice:**
- Estimate scale for common systems
- Practice back-of-envelope calculations

---

### 1.2 Scalability Concepts

**Topics:**
- Horizontal vs Vertical Scaling
- Load Balancing
- Caching Strategies
- Database Scaling (Read Replicas, Sharding)
- CDN and Edge Computing

**Resources:**
- [Scalability Concepts](./Scalability-Concepts.md)

**Practice:**
- Design scaling strategies for systems
- Compare different scaling approaches

---

### 1.3 Database Design

**Topics:**
- SQL vs NoSQL
- Database Indexing
- ACID Properties
- CAP Theorem
- Consistency Models
- Database Sharding Strategies

**Resources:**
- [Database Design](./Database-Design.md)

**Practice:**
- Design database schema for problems
- Choose appropriate database type

---

## 📚 Phase 2: Core System Design (Week 3-5)

### 2.1 Scaling Systems (Week 3)

**Problems to Study:**
1. URL Shortener
2. Distributed Cache
3. Web Crawler
4. Notification System
5. Rate Limiter

**Resources:**
- [Scaling Systems Questions](../../02-HLD-Questions/Scaling-Systems/Questions.md)

**Focus Areas:**
- Horizontal scaling strategies
- Caching at multiple levels
- Load distribution
- Performance optimization

---

### 2.2 Distributed Systems (Week 4)

**Problems to Study:**
1. Distributed Message Queue
2. Distributed Cache with Consistency
3. Distributed Lock Service
4. Distributed File Storage

**Resources:**
- [Distributed Systems Questions](../../02-HLD-Questions/Distributed-Systems/Questions.md)

**Focus Areas:**
- Consistency models
- Consensus protocols
- Partitioning and replication
- Fault tolerance

---

### 2.3 Storage Systems (Week 5)

**Problems to Study:**
1. Distributed File Storage
2. Database Design for Scale
3. Object Storage System
4. Time-Series Database

**Resources:**
- [Storage Systems Questions](../../02-HLD-Questions/Storage-Systems/Questions.md)

**Focus Areas:**
- Data partitioning
- Replication strategies
- Storage optimization
- Query optimization

---

## 📚 Phase 3: Real-World Systems (Week 6-7)

### 3.1 Large-Scale Applications

**Systems to Design:**
1. Design Twitter/X
2. Design Instagram
3. Design Uber
4. Design Netflix
5. Design WhatsApp
6. Design Amazon (E-commerce)
7. Design Google Drive
8. Design YouTube

**Approach:**
1. Clarify requirements and scale
2. Design core components
3. Design data models
4. Address scalability
5. Handle failures
6. Discuss trade-offs

---

### 3.2 Specialized Systems

**Systems to Study:**
1. Search Engine
2. Recommendation System
3. Real-time Analytics
4. Payment Processing System
5. API Gateway

---

## 📚 Phase 4: Advanced Topics (Week 8)

### 4.1 Microservices Architecture

**Topics:**
- Service Decomposition
- Service Communication (Sync vs Async)
- API Gateway
- Service Discovery
- Circuit Breakers
- Distributed Tracing

---

### 4.2 Real-Time Systems

**Topics:**
- WebSockets
- Server-Sent Events
- Message Queues for Real-time
- Event Sourcing
- CQRS (Command Query Responsibility Segregation)

**Resources:**
- [Real-Time Systems Questions](../../02-HLD-Questions/Real-Time-Systems/Questions.md)

---

### 4.3 Security and Reliability

**Topics:**
- Authentication and Authorization
- Rate Limiting
- DDoS Protection
- Data Encryption
- Backup and Disaster Recovery
- Monitoring and Alerting

---

## 📚 Phase 5: Practice and Mock Interviews (Week 9-10)

### 5.1 Problem Solving Practice

**Daily Practice:**
- Design 1-2 systems
- Time yourself (45-60 minutes)
- Draw architecture diagrams
- Estimate scale
- Discuss trade-offs

**Resources:**
- All problem sets in [02-HLD-Questions](../../02-HLD-Questions/)

---

### 5.2 Mock Interviews

**Practice:**
- Mock interviews with peers
- Record and review sessions
- Focus on communication
- Practice explaining trade-offs
- Handle follow-up questions

---

## 📝 Study Tips

1. **Understand Trade-offs**: Every design decision has pros and cons
2. **Estimate First**: Always calculate scale before designing
3. **Start Simple**: Get basic design right, then optimize
4. **Think Scalability**: How does it scale to 10x, 100x?
5. **Handle Failures**: What happens when components fail?
6. **Draw Diagrams**: Visual representation helps communication
7. **Practice Explaining**: Explain your design clearly

---

## 🎯 Interview Day Checklist

- [ ] Review scalability patterns
- [ ] Review database design concepts
- [ ] Practice 1-2 system designs
- [ ] Review CAP theorem and consistency
- [ ] Prepare questions to ask interviewer
- [ ] Review common system design patterns

---

## 📖 Recommended Books

1. **Designing Data-Intensive Applications** - Martin Kleppmann (Must Read)
2. **System Design Interview** - Alex Xu (Interview Prep)
3. **High Performance Browser Networking** - Ilya Grigorik (Networking)

---

## 🔗 Quick Links

- [HLD Questions Index](../../02-HLD-Questions/README.md)
- [Scaling Systems](../../02-HLD-Questions/Scaling-Systems/Questions.md)
- [Distributed Systems](../../02-HLD-Questions/Distributed-Systems/Questions.md)

---

## 📊 Common System Design Patterns

1. **Load Balancing**: Distribute traffic across servers
2. **Caching**: Reduce latency and load
3. **Database Replication**: Improve availability and read performance
4. **Database Sharding**: Scale writes
5. **CDN**: Reduce latency globally
6. **Message Queues**: Decouple services, handle spikes
7. **Microservices**: Scale services independently

---

**Remember**: System design is about trade-offs. There's no perfect solution, only appropriate solutions for given constraints!

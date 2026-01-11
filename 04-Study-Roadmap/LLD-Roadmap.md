# Low-Level Design (LLD) Study Roadmap

A comprehensive roadmap for mastering Low-Level Design for SDE2 backend interviews.

## 📚 Phase 1: Fundamentals (Week 1-2)

### 1.1 Object-Oriented Programming (OOP)

**Topics:**
- Classes and Objects
- Encapsulation
- Inheritance
- Polymorphism (Compile-time and Runtime)
- Abstraction
- Interfaces vs Abstract Classes

**Resources:**
- [OOP Fundamentals](./OOP-Fundamentals.md)
- Practice: Design basic classes (Bank Account, Library Book, etc.)

**Practice Questions:**
- Design a Bank Account system
- Design a Library Book system
- Design a Vehicle hierarchy (Car, Bike, Truck)

---

### 1.2 SOLID Principles

**Topics:**
- **S**ingle Responsibility Principle (SRP)
- **O**pen/Closed Principle (OCP)
- **L**iskov Substitution Principle (LSP)
- **I**nterface Segregation Principle (ISP)
- **D**ependency Inversion Principle (DIP)

**Resources:**
- [SOLID Principles](./SOLID-Principles.md)
- Read: "Clean Code" by Robert C. Martin

**Practice:**
- Refactor code to follow SOLID principles
- Identify violations in existing code

---

### 1.3 UML Diagrams

**Topics:**
- Class Diagrams (relationships, multiplicities)
- Sequence Diagrams
- State Diagrams
- Use Case Diagrams

**Resources:**
- [UML Basics](./UML-Basics.md)
- Tools: Draw.io, PlantUML, Lucidchart

**Practice:**
- Draw class diagrams for problems
- Create sequence diagrams for workflows

---

## 📚 Phase 2: Design Patterns (Week 3-5)

### 2.1 Creational Patterns (Week 3)

**Patterns to Learn:**
1. Singleton
2. Factory Method
3. Abstract Factory
4. Builder
5. Prototype

**Resources:**
- [Creational Patterns Questions](../../01-LLD-Questions/Creational-Patterns/Questions.md)
- "Head First Design Patterns" book

**Practice:**
- Implement each pattern
- Identify when to use which pattern
- Solve problems using patterns

---

### 2.2 Structural Patterns (Week 4)

**Patterns to Learn:**
1. Adapter
2. Bridge
3. Composite
4. Decorator
5. Facade
6. Flyweight
7. Proxy

**Resources:**
- [Structural Patterns Questions](../../01-LLD-Questions/Structural-Patterns/Questions.md)

**Practice:**
- Implement adapter for third-party integrations
- Use composite for tree structures
- Apply decorator for feature addition

---

### 2.3 Behavioral Patterns (Week 5)

**Patterns to Learn:**
1. Observer
2. Strategy
3. Command
4. State
5. Chain of Responsibility
6. Template Method
7. Mediator
8. Memento

**Resources:**
- [Behavioral Patterns Questions](../../01-LLD-Questions/Behavioral-Patterns/Questions.md)

**Practice:**
- Implement observer for event systems
- Use state pattern for state machines
- Apply strategy for algorithm selection

---

## 📚 Phase 3: Classical Problems (Week 6-7)

### 3.1 Core Classical Problems

**Problems to Solve:**
1. Parking Lot System
2. ATM Machine
3. Elevator System
4. Library Management System
5. Hotel Room Booking System
6. Chess Game
7. Tic-Tac-Toe
8. Vending Machine

**Resources:**
- [Classical Problems](../../01-LLD-Questions/Classical-Problems/Questions.md)

**Approach:**
1. Understand requirements
2. Identify entities and relationships
3. Apply appropriate design patterns
4. Handle edge cases
5. Draw class diagrams

---

### 3.2 Real-World Systems

**Problems to Solve:**
1. E-commerce Platform (core components)
2. Social Media Platform (core features)
3. File System
4. Chat Application
5. Rate Limiter
6. Inventory Management System
7. Task Management System

**Resources:**
- [Real-World Systems](../../01-LLD-Questions/Real-World-Systems/Questions.md)

---

## 📚 Phase 4: Advanced Topics (Week 8)

### 4.1 Data Modeling

**Topics:**
- Database Design
- Entity Relationships (One-to-One, One-to-Many, Many-to-Many)
- Normalization
- Indexing Strategies
- NoSQL vs SQL

**Practice:**
- Design database schema for problems
- Create ER diagrams

---

### 4.2 Concurrency and Multithreading

**Topics:**
- Thread safety
- Synchronization
- Deadlocks and race conditions
- Thread pools
- Concurrent data structures

**Practice:**
- Make designs thread-safe
- Handle concurrent access

---

### 4.3 Error Handling and Logging

**Topics:**
- Exception handling strategies
- Error propagation
- Logging frameworks
- Error recovery

---

## 📚 Phase 5: Practice and Mock Interviews (Week 9-10)

### 5.1 Problem Solving Practice

**Daily Practice:**
- Solve 2-3 LLD problems
- Time yourself (45-60 minutes)
- Draw diagrams
- Write code structure
- Explain your approach

**Resources:**
- All problem sets in [01-LLD-Questions](../../01-LLD-Questions/)

---

### 5.2 Mock Interviews

**Practice:**
- Mock interviews with peers
- Record and review your sessions
- Focus on communication
- Practice explaining trade-offs

---

## 📝 Study Tips

1. **Understand, Don't Memorize**: Understand why patterns exist and when to use them
2. **Practice Coding**: Don't just read, implement solutions
3. **Draw Diagrams**: Visual representation helps understanding
4. **Explain Aloud**: Practice explaining your design
5. **Review Solutions**: Compare your approach with others
6. **Time Management**: Practice solving problems within time limits

---

## 🎯 Interview Day Checklist

- [ ] Review SOLID principles
- [ ] Review common design patterns
- [ ] Practice 2-3 problems
- [ ] Prepare questions to ask interviewer
- [ ] Review your past solutions

---

## 📖 Recommended Books

1. **Head First Design Patterns** - Best for learning patterns
2. **Clean Code** - Code quality and SOLID principles
3. **Design Patterns: Elements of Reusable OO Software** - Gang of Four (reference)

---

## 🔗 Quick Links

- [LLD Questions Index](../../01-LLD-Questions/README.md)
- [Design Patterns Overview](../../01-LLD-Questions/Design-Patterns-Overview.md)
- [Practice Problems](../../06-Practice-Problems/)

---

**Remember**: Mastery comes from practice. Solve problems regularly and explain your designs clearly!

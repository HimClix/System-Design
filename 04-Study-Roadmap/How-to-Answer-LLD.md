# How to Answer a LLD Interview Problem

Based on best practices and the awesome-low-level-design repository approach.

## 🎯 Interview Template

Use this structured approach for every LLD problem:

### 1. Clarify Requirements (5 minutes)

**Ask Questions About:**
- **Scope**: What features are in scope vs out of scope?
- **Constraints**: Any specific requirements or limitations?
- **Scale**: Expected number of users, transactions, data?
- **Edge Cases**: How should system handle errors, failures?

**Example Questions:**
- "Should I design the entire system or focus on core components?"
- "What's the expected scale? (users, transactions per second)"
- "Are there any specific requirements I should know about?"
- "How should the system handle concurrent access?"

### 2. Identify Core Entities (5 minutes)

**Find Nouns in Problem Statement:**
- These become your classes
- Identify relationships between entities
- Think about attributes and behaviors

**Example for Parking Lot:**
- Entities: ParkingLot, ParkingSpot, Vehicle, Ticket, Payment
- Relationships: ParkingLot has many ParkingSpots, Vehicle gets Ticket

### 3. Define Class Structure (10 minutes)

**For Each Class, Define:**
- **Attributes**: What data does it store?
- **Methods**: What operations does it support?
- **Relationships**: How does it relate to other classes?
- **Responsibilities**: What is this class responsible for?

**Use SOLID Principles:**
- Single Responsibility: Each class has one reason to change
- Open/Closed: Open for extension, closed for modification
- Liskov Substitution: Subtypes must be substitutable
- Interface Segregation: Many specific interfaces vs one general
- Dependency Inversion: Depend on abstractions, not concretions

### 4. Apply Design Patterns (10 minutes)

**Identify Where Patterns Apply:**
- **Creational**: How are objects created? (Factory, Builder, Singleton)
- **Structural**: How are objects composed? (Adapter, Decorator, Facade)
- **Behavioral**: How do objects interact? (Observer, Strategy, State)

**Common Pattern Applications:**
- State Machine → State Pattern
- Multiple ways to do something → Strategy Pattern
- One-to-many notifications → Observer Pattern
- Complex object construction → Builder Pattern
- Single instance needed → Singleton Pattern

### 5. Design Relationships (5 minutes)

**Define Relationships:**
- **Association**: "Uses" relationship (weak)
- **Aggregation**: "Has-a" relationship (weak ownership)
- **Composition**: "Part-of" relationship (strong ownership)
- **Inheritance**: "Is-a" relationship

**Example:**
- ParkingLot **has** ParkingSpots (Composition)
- Vehicle **gets** Ticket (Association)
- Car **is-a** Vehicle (Inheritance)

### 6. Handle Edge Cases (5 minutes)

**Think About:**
- **Error Scenarios**: What can go wrong?
- **Boundary Conditions**: Empty, full, null cases
- **Concurrency**: Multiple users accessing simultaneously
- **Invalid Input**: How to validate and handle?

**Common Edge Cases:**
- No available resources
- Invalid input parameters
- Concurrent modifications
- Resource exhaustion
- State transitions

### 7. Draw Class Diagram (5 minutes)

**Include:**
- All classes with key attributes and methods
- Relationships with multiplicities
- Inheritance hierarchies
- Interfaces and abstract classes

**Tools**: Draw.io, PlantUML, or whiteboard

### 8. Discuss Trade-offs (5 minutes)

**Be Ready to Discuss:**
- **Design Decisions**: Why this approach?
- **Alternatives**: What other options exist?
- **Trade-offs**: Pros and cons of your design
- **Scalability**: How would you scale this?

## 📋 Example: Parking Lot System

### Step 1: Clarify Requirements

**Questions Asked:**
- Q: Multiple vehicle types? A: Yes, Car, Motorcycle, Truck
- Q: Multiple floors? A: Start with single floor, can extend
- Q: Pricing? A: Time-based, different rates per vehicle type
- Q: Reservations? A: Not in initial version

### Step 2: Identify Entities

- ParkingLot
- ParkingSpot
- Vehicle (Car, Motorcycle, Truck)
- Ticket
- Payment

### Step 3: Class Structure

```java
class ParkingLot {
    List<ParkingSpot> spots;
    Map<String, Ticket> activeTickets;
    
    Ticket parkVehicle(Vehicle vehicle);
    double unparkVehicle(String ticketId);
    int getAvailableSpots(VehicleType type);
}

class ParkingSpot {
    int spotId;
    SpotSize size;
    boolean isOccupied;
    Vehicle vehicle;
    
    boolean canPark(Vehicle vehicle);
    void park(Vehicle vehicle);
    void unpark();
}

class Vehicle {
    String licensePlate;
    VehicleType type;
    // getters, setters
}

class Ticket {
    String ticketId;
    Vehicle vehicle;
    ParkingSpot spot;
    Date entryTime;
    
    long getDuration();
}
```

### Step 4: Apply Patterns

- **State Pattern**: ParkingSpot states (Available, Occupied, Maintenance)
- **Strategy Pattern**: Different pricing strategies per vehicle type
- **Factory Pattern**: Creating different vehicle types

### Step 5: Relationships

- ParkingLot **composes** ParkingSpots (1 to many)
- Vehicle **gets** Ticket (1 to 1)
- Car **inherits** Vehicle (is-a)

### Step 6: Edge Cases

- No spots available → Return error
- Invalid ticket → Validate before unparking
- Concurrent parking → Thread-safe operations
- Spot maintenance → Mark unavailable

### Step 7: Class Diagram

```
ParkingLot
  ├── List<ParkingSpot>
  └── Map<String, Ticket>

ParkingSpot
  ├── spotId: int
  ├── size: SpotSize
  ├── isOccupied: boolean
  └── vehicle: Vehicle

Vehicle (abstract)
  ├── licensePlate: String
  └── type: VehicleType

Car extends Vehicle
Motorcycle extends Vehicle
Truck extends Vehicle

Ticket
  ├── ticketId: String
  ├── vehicle: Vehicle
  ├── spot: ParkingSpot
  └── entryTime: Date
```

### Step 8: Trade-offs

- **In-memory vs Database**: In-memory for interview, database for production
- **Synchronous vs Async**: Synchronous for simplicity, async for scale
- **State Management**: State pattern vs simple boolean flags

## 💡 Key Tips

1. **Think Aloud**: Explain your thought process
2. **Ask Questions**: Don't assume, clarify requirements
3. **Start Simple**: Get basic design right, then add complexity
4. **Justify Decisions**: Explain why you chose this approach
5. **Handle Feedback**: Incorporate interviewer suggestions
6. **Time Management**: Don't spend too long on one step

## 🚫 Common Mistakes to Avoid

1. ❌ Jumping to code without design
2. ❌ Not asking clarifying questions
3. ❌ Over-engineering (too many patterns)
4. ❌ Ignoring edge cases
5. ❌ Not explaining trade-offs
6. ❌ Poor communication

## ✅ Checklist

Before moving to next step, ensure:
- [ ] Requirements are clear
- [ ] All entities identified
- [ ] Classes have clear responsibilities
- [ ] Patterns applied appropriately
- [ ] Relationships defined
- [ ] Edge cases considered
- [ ] Diagram drawn (if time permits)
- [ ] Trade-offs discussed

---

**Remember**: The interviewer wants to see your thought process, not just the final design. Communicate clearly and justify your decisions!

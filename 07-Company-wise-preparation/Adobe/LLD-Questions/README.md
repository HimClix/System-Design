# Adobe - Low-Level Design Questions

Adobe-specific LLD questions focused on creative software and cloud services.

## Common LLD Questions at Adobe

### 1. Design a Hit Counter/Webpage Visits Counter - Multi-Threaded

**Problem Statement**: Design a hit counter that tracks webpage visits with thread-safe operations.

**Why This Question?**
- **Common Question**: Asked at Adobe
- **Concurrency**: Multi-threading critical
- **Performance**: High throughput requirements

**Key Design Patterns**:
- **Singleton Pattern**: Single counter instance
- **Thread Safety**: Synchronization mechanisms

**Key Entities**:
- `HitCounter`: Main counter
- `TimeWindow`: Time-based windows
- `Counter`: Visit counter

**Approach**:
1. Design thread-safe counter
2. Implement time-window based counting
3. Handle concurrent increments
4. Optimize for performance
5. Handle memory constraints

**Edge Cases**:
- High concurrent requests
- Time window boundaries
- Memory limits
- Counter overflow
- Distributed systems

---

### 2. Design Chess Game

**Problem Statement**: Design a chess game with move validation, game state management, and multiplayer support.

**Why This Question?**
- **Adobe Question**: Asked in interviews
- **Complex Rules**: Chess has complex rules
- **State Management**: Game state transitions

**Key Design Patterns**:
- **Factory Pattern**: Creating pieces
- **State Pattern**: Game states
- **Command Pattern**: Move operations

**Key Entities**:
- `ChessGame`: Main game
- `Board`: Chess board
- `Piece`: Chess pieces
- `Move`: Game move
- `Player`: Game player

**Approach**:
1. Model chess board and pieces
2. Implement move validation
3. Game state management
4. Check/checkmate detection
5. Multiplayer support

**Edge Cases**:
- Invalid moves
- Check/checkmate scenarios
- Stalemate
- Castling and en passant
- Concurrent moves

---

### 3. Design a Simple Elevator System - Multiple Lifts

**Problem Statement**: Design an elevator system with multiple elevators, request handling, and optimal scheduling.

**Why This Question?**
- **Adobe Question**: Asked in interviews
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

## 📝 Adobe Interview Tips

1. **Creative Software**: Understanding of creative tools
2. **Cloud Services**: Adobe Creative Cloud
3. **Performance**: High-performance applications
4. **State Management**: Complex state machines
5. **Multi-Threading**: Concurrency handling

---

## 🔗 Related Resources

- [Adobe HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)

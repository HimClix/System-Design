# Classical LLD Problems

These are the most frequently asked problems in LLD interviews. Master these to build a strong foundation.

## 1. Design a Parking Lot System

### Problem Statement
Design a parking lot system that can handle multiple types of vehicles (Car, Motorcycle, Truck) with different parking spot sizes. The system should support parking, unparking, and finding available spots.

### Why This Question?
- **Frequency**: One of the most common LLD questions. Tests OOP fundamentals and system design thinking.
- **Relevance**: Demonstrates entity modeling, state management, and business logic implementation.
- **Interview Value**: Interviewers can extend with features like pricing, reservations, multiple floors, etc.

### Key Design Patterns
- **State Pattern**: Parking spots have states (Available, Occupied, Reserved)
- **Strategy Pattern**: Different pricing strategies for different vehicle types
- **Factory Pattern**: Creating different vehicle types

### Key Entities
- `ParkingLot`: Main system managing spots and vehicles
- `ParkingSpot`: Individual parking space with size and state
- `Vehicle`: Abstract class (Car, Motorcycle, Truck)
- `Ticket`: Generated when vehicle parks
- `ParkingLotManager`: Handles operations

### Approach
1. Model entities: Vehicle, ParkingSpot, ParkingLot, Ticket
2. Define spot sizes: Small (Motorcycle), Medium (Car), Large (Truck)
3. Implement parking: Find suitable spot, mark occupied, generate ticket
4. Implement unparking: Validate ticket, calculate fee, free spot
5. Handle edge cases: No spots available, invalid tickets, spot maintenance

### Edge Cases
- Multiple vehicles of same type
- Partial parking (truck in multiple spots)
- Spot maintenance mode
- Concurrent parking/unparking
- Ticket expiration

### Common Extensions
- Multiple floors
- Pricing based on duration
- Reservation system
- VIP parking spots
- Electric vehicle charging stations

---

## 2. Design an ATM Machine

### Problem Statement
Design an ATM system that supports cash withdrawal, balance inquiry, PIN change, and mini statement. The system should handle authentication, transaction logging, and cash availability.

### Why This Question?
- **Frequency**: Very common in interviews. Tests state management and transaction handling.
- **Relevance**: Demonstrates security considerations, state machines, and error handling.
- **Interview Value**: Can be extended with features like check deposit, bill payment, etc.

### Key Design Patterns
- **State Pattern**: ATM states (Idle, Authenticated, Processing, OutOfService)
- **Command Pattern**: Different transaction types
- **Singleton Pattern**: ATM hardware interface

### Key Entities
- `ATM`: Main machine managing state and operations
- `ATMState`: Current state of ATM
- `Card`: User's card information
- `Account`: Bank account with balance
- `Transaction`: Base class for all operations
- `BankService`: Interface to bank backend

### Approach
1. Model states: Idle, CardInserted, Authenticated, Processing, OutOfService
2. Implement authentication: Card validation, PIN verification
3. Implement transactions: Withdrawal, Balance Inquiry, PIN Change
4. Handle cash management: Cash availability, dispensing
5. Log all transactions for audit

### Edge Cases
- Invalid PIN attempts (lock card after 3 tries)
- Insufficient balance
- ATM out of cash
- Network failure during transaction
- Card stuck in machine
- Concurrent access (though typically prevented by hardware)

### Common Extensions
- Multiple account types (Savings, Checking)
- Bill payments
- Check deposits
- Multi-currency support
- Biometric authentication

---

## 3. Design an Elevator System

### Problem Statement
Design an elevator system for a building with multiple elevators and floors. The system should handle elevator requests, optimize elevator assignment, and manage elevator movement.

### Why This Question?
- **Frequency**: Extremely common. Tests complex state management and algorithm design.
- **Relevance**: Demonstrates scheduling algorithms, state machines, and optimization.
- **Interview Value**: Can extend with features like priority floors, maintenance mode, energy optimization.

### Key Design Patterns
- **State Pattern**: Elevator states (Idle, Moving, Stopped)
- **Strategy Pattern**: Different scheduling algorithms (FCFS, Nearest First, Look Algorithm)
- **Observer Pattern**: Floor buttons observing elevator status

### Key Entities
- `Elevator`: Individual elevator with current floor and direction
- `ElevatorController`: Manages multiple elevators
- `Floor`: Building floor with up/down buttons
- `Request`: Elevator request from floor or inside elevator
- `Scheduler`: Assigns requests to elevators

### Approach
1. Model elevator: Current floor, direction, state, destination queue
2. Implement request handling: External (floor buttons) and internal (elevator buttons)
3. Design scheduling algorithm: Assign requests to optimal elevator
4. Handle movement: Move elevator, stop at requested floors
5. Optimize: Minimize wait time, reduce unnecessary stops

### Edge Cases
- Multiple requests on same floor
- Request cancellation
- Elevator maintenance mode
- Power failure (elevator stuck)
- Overweight detection
- Emergency stop

### Common Extensions
- Multiple elevators with different capacities
- Priority floors (executive floors)
- Energy-efficient scheduling
- Predictive scheduling based on time patterns
- Express elevators (skip certain floors)

---

## 4. Design a Library Management System

### Problem Statement
Design a library system that manages books, members, borrowing, and returns. Support features like book search, reservation, fine calculation, and member management.

### Why This Question?
- **Frequency**: Common in interviews. Tests entity relationships and business logic.
- **Relevance**: Demonstrates one-to-many relationships, state management, and rule enforcement.
- **Interview Value**: Can extend with features like online access, inter-library loans, etc.

### Key Design Patterns
- **Factory Pattern**: Creating different book types
- **Observer Pattern**: Notifications for reservations
- **Strategy Pattern**: Different fine calculation strategies

### Key Entities
- `Book`: Library book with details and availability
- `BookItem`: Physical copy of a book
- `Member`: Library member
- `Reservation`: Book reservation
- `Loan`: Active book loan
- `Fine`: Calculated fine for overdue books
- `Library`: Main system managing all entities

### Approach
1. Model entities: Book, BookItem, Member, Loan, Reservation
2. Implement borrowing: Check availability, create loan, update book status
3. Implement return: Validate loan, calculate fine if overdue, update availability
4. Handle reservations: Queue system when book unavailable
5. Implement search: Search by title, author, ISBN, category

### Edge Cases
- Multiple copies of same book
- Member borrowing limit
- Book lost or damaged
- Reservation expiration
- Concurrent borrow requests
- Member account suspension

### Common Extensions
- Digital books and e-readers
- Inter-library loans
- Book recommendations
- Member tiers (premium members)
- Book reviews and ratings

---

## 5. Design a Hotel Room Booking System

### Problem Statement
Design a hotel booking system that handles room reservations, check-in, check-out, and room availability. Support different room types, pricing, and date ranges.

### Why This Question?
- **Frequency**: Very common. Tests date handling and availability management.
- **Relevance**: Demonstrates booking systems, conflict resolution, and pricing strategies.
- **Interview Value**: Can extend with features like cancellations, room service, loyalty programs.

### Key Design Patterns
- **Factory Pattern**: Different room types
- **Strategy Pattern**: Pricing strategies (seasonal, dynamic)
- **State Pattern**: Room states (Available, Occupied, Maintenance)

### Key Entities
- `Hotel`: Main system
- `Room`: Individual room with type and amenities
- `RoomType`: Standard, Deluxe, Suite, etc.
- `Booking`: Reservation with dates and guest
- `Guest`: Hotel guest information
- `Payment`: Payment processing

### Approach
1. Model entities: Hotel, Room, RoomType, Booking, Guest
2. Implement booking: Check availability for date range, create booking
3. Handle check-in: Validate booking, assign room, update status
4. Handle check-out: Calculate charges, free room, process payment
5. Manage availability: Track room availability by date

### Edge Cases
- Overlapping bookings (prevent double booking)
- Early check-in / late check-out
- Room maintenance blocking availability
- Cancellation and refunds
- No-show handling
- Room upgrades/downgrades

### Common Extensions
- Multiple hotels (chain)
- Room service and amenities
- Loyalty program integration
- Dynamic pricing
- Waitlist for fully booked dates

---

## 6. Design a Chess Game

### Problem Statement
Design a chess game that supports two players, piece movement validation, turn management, and game state (check, checkmate, stalemate).

### Why This Question?
- **Frequency**: Common for testing complex rule implementation.
- **Relevance**: Demonstrates rule engines, state validation, and game logic.
- **Interview Value**: Can extend with features like move history, undo, AI opponent, online play.

### Key Design Patterns
- **Strategy Pattern**: Different movement rules for each piece
- **Command Pattern**: Move commands with undo capability
- **State Pattern**: Game states (Playing, Check, Checkmate, Stalemate)

### Key Entities
- `Board`: 8x8 chess board
- `Piece`: Abstract piece class
- `Pawn`, `Rook`, `Knight`, `Bishop`, `Queen`, `King`: Concrete pieces
- `Move`: Represents a move
- `Player`: Game player (White/Black)
- `Game`: Main game controller
- `GameState`: Current game state

### Approach
1. Model board: 8x8 grid with pieces
2. Implement pieces: Each piece with movement rules
3. Validate moves: Check piece rules, check for check, check for checkmate
4. Manage turns: Alternate between players
5. Handle special moves: Castling, en passant, promotion

### Edge Cases
- Invalid moves (blocked path, own piece)
- Move putting own king in check
- Check detection
- Checkmate detection
- Stalemate detection
- Draw conditions (threefold repetition, 50-move rule)

### Common Extensions
- Move history and undo
- Timer/clock
- AI opponent
- Online multiplayer
- Game replay
- Analysis mode

---

## 7. Design a Tic-Tac-Toe Game

### Problem Statement
Design a tic-tac-toe game for two players. Support move validation, win detection, and game reset. Optionally support AI opponent.

### Why This Question?
- **Frequency**: Common simpler alternative to Chess. Good for testing basic game logic.
- **Relevance**: Demonstrates game state management, win condition checking, and simple AI.
- **Interview Value**: Can extend with features like different board sizes, AI difficulty levels.

### Key Design Patterns
- **State Pattern**: Game states (Playing, Won, Draw)
- **Strategy Pattern**: Different AI strategies (Random, Minimax)

### Key Entities
- `Board`: 3x3 game board
- `Player`: Game player (X or O)
- `Move`: Player move with position
- `Game`: Main game controller
- `AIPlayer`: Optional AI opponent

### Approach
1. Model board: 3x3 grid with cells
2. Implement moves: Validate position, update board, switch player
3. Check win: Check rows, columns, diagonals
4. Check draw: Board full with no winner
5. Optional: Implement minimax AI

### Edge Cases
- Invalid position (out of bounds, already occupied)
- Game already finished
- Concurrent moves (if online)
- Board reset

### Common Extensions
- Variable board size (NxN)
- AI with different difficulty levels
- Online multiplayer
- Tournament mode
- Move history

---

## 8. Design a Vending Machine

### Problem Statement
Design a vending machine that dispenses products based on money inserted and product selection. Handle change, inventory management, and product availability.

### Why This Question?
- **Frequency**: Very common. Tests state machine design.
- **Relevance**: Demonstrates state management, inventory tracking, and transaction handling.
- **Interview Value**: Can extend with features like card payment, product recommendations, maintenance mode.

### Key Design Patterns
- **State Pattern**: Machine states (Idle, HasMoney, Dispensing, OutOfStock)
- **Strategy Pattern**: Different payment methods

### Key Entities
- `VendingMachine`: Main machine
- `VendingMachineState`: Current state
- `Product`: Items in machine
- `Inventory`: Product inventory management
- `Payment`: Payment processing (coins, notes, card)
- `Dispenser`: Product dispensing mechanism

### Approach
1. Model states: Idle, HasMoney, Dispensing, OutOfStock, Maintenance
2. Implement money insertion: Accept coins/notes, track amount
3. Handle product selection: Validate availability, check sufficient payment
4. Dispense product: Update inventory, calculate and return change
5. Handle errors: Insufficient funds, out of stock, change unavailable

### Edge Cases
- Exact change unavailable
- Product out of stock
- Insufficient payment
- Product stuck in dispenser
- Machine maintenance mode
- Power failure during transaction

### Common Extensions
- Card payment integration
- Product recommendations
- Multiple product selection
- Loyalty points
- Remote inventory monitoring
- Temperature-controlled products

---

## 9. Design a Snake and Ladder Game

### Problem Statement
Design the classic Snake and Ladder board game for multiple players. The game should support dice rolling, move validation, snake and ladder handling, and win condition detection.

### Why This Question?
- **Frequency**: Common for testing game logic and state management.
- **Relevance**: Demonstrates game state management, player turns, and rule implementation.
- **Interview Value**: Can extend with features like different board sizes, special squares, multiplayer online.

### Key Design Patterns
- **State Pattern**: Game states (NotStarted, InProgress, Finished)
- **Strategy Pattern**: Different game rules and board configurations
- **Observer Pattern**: Game state updates and notifications

### Key Entities
- `Game`: Main game controller
- `Board`: Game board with squares, snakes, and ladders
- `Player`: Game player
- `Dice`: Dice for rolling
- `Square`: Board square (normal, snake head, ladder bottom)
- `Snake`: Snake from higher to lower square
- `Ladder`: Ladder from lower to higher square

### Approach
1. Model board: 100 squares with snakes and ladders
2. Implement player turns: Roll dice, move player
3. Handle snakes: Move player to tail position
4. Handle ladders: Move player to top position
5. Check win condition: Player reaches square 100
6. Support multiple players with turn rotation

### Edge Cases
- Dice roll exceeds board (player stays at 100)
- Landing on snake head or ladder bottom
- Multiple players on same square
- Game with no winner (infinite loop prevention)
- Invalid dice roll

### Common Extensions
- Different board sizes
- Special squares (extra turn, skip turn)
- Online multiplayer
- Game history and replay
- Custom snake and ladder positions

---

## 📝 Practice Strategy

1. **Start with Core Entities**: Identify main objects and their relationships
2. **Define States**: Model state transitions clearly
3. **Handle Edge Cases**: Think about failure scenarios
4. **Draw Diagrams**: Visualize class relationships
5. **Code Incrementally**: Start with basic functionality, then add features
6. **Test Your Design**: Walk through scenarios mentally

---

## 🔗 Related Resources

- [OOP Fundamentals](../04-Study-Roadmap/OOP-Fundamentals.md)
- [State Pattern Examples](../Behavioral-Patterns/Questions.md#2-design-a-vending-machine-state-pattern)
- [Practice Problems](../06-Practice-Problems/)

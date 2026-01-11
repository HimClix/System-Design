# Time-Limited Machine Coding Questions

These problems should be solvable in 60-90 minutes with focus on core functionality.

## 1. Design a Parking Lot System (Basic)

### Problem Statement
Implement a parking lot system that can park and unpark vehicles. Support different vehicle types (Car, Motorcycle) with different spot sizes. Calculate parking fees based on duration.

### Time: 90 minutes

### Core Features (Must Have)
- Park a vehicle (find available spot)
- Unpark a vehicle (calculate fee)
- Check available spots
- Support Car and Motorcycle

### Nice-to-Have Features
- Multiple floors
- Different spot sizes
- Fee calculation based on vehicle type
- Spot reservation

### Approach
1. **Design Classes (10 min)**: Vehicle, ParkingSpot, ParkingLot, Ticket
2. **Implement Parking (20 min)**: Find spot, assign, generate ticket
3. **Implement Unparking (20 min)**: Validate ticket, calculate fee, free spot
4. **Add Vehicle Types (15 min)**: Car, Motorcycle with size requirements
5. **Fee Calculation (15 min)**: Time-based pricing
6. **Testing & Edge Cases (10 min)**: Handle errors, validate inputs

### Key Classes
```java
class Vehicle {
    String licensePlate;
    VehicleType type;
}

class ParkingSpot {
    int spotId;
    SpotSize size;
    boolean isOccupied;
    Vehicle vehicle;
}

class ParkingLot {
    List<ParkingSpot> spots;
    Map<String, Ticket> activeTickets;
    
    Ticket parkVehicle(Vehicle vehicle);
    double unparkVehicle(String ticketId);
}
```

### Edge Cases
- No spots available
- Invalid ticket
- Vehicle already parked
- Spot already occupied

---

## 2. Design a Snake Game

### Problem Statement
Implement a classic Snake game with a snake that moves, eats food, grows, and dies on collision with walls or itself. Support keyboard controls and score tracking.

### Time: 90 minutes

### Core Features (Must Have)
- Snake movement (up, down, left, right)
- Food generation
- Snake growth on eating food
- Collision detection (walls, self)
- Score tracking
- Game over condition

### Nice-to-Have Features
- Multiple difficulty levels
- High score persistence
- Pause functionality
- Different food types with different points

### Approach
1. **Game Board (15 min)**: Grid representation, boundaries
2. **Snake Class (20 min)**: Body segments, movement, direction
3. **Food Generation (10 min)**: Random food placement
4. **Game Logic (25 min)**: Movement, collision, growth, score
5. **Input Handling (10 min)**: Keyboard controls
6. **Testing (10 min)**: Test movement, collisions, edge cases

### Key Classes
```java
class Snake {
    List<Point> body;
    Direction direction;
    
    void move();
    void grow();
    boolean checkCollision(int boardWidth, int boardHeight);
}

class Game {
    Snake snake;
    Point food;
    int score;
    boolean gameOver;
    
    void update();
    void generateFood();
}
```

### Edge Cases
- Snake at board boundaries
- Food spawning on snake body
- Rapid direction changes
- Snake filling entire board

---

## 3. Design a Splitwise (Simplified)

### Problem Statement
Implement a simplified expense sharing app where users can add expenses, split them equally or unequally, and see who owes whom. Calculate and simplify debts.

### Time: 90 minutes

### Core Features (Must Have)
- Add user
- Add expense (paid by, amount, participants)
- Split equally or by amount
- Show balances (who owes whom)
- Simplify debts (minimize transactions)

### Nice-to-Have Features
- Groups for expenses
- Expense history
- Settle up functionality
- Different split types (percentage, shares)

### Approach
1. **User & Expense Models (15 min)**: User, Expense classes
2. **Add Expense (20 min)**: Create expense, update balances
3. **Balance Calculation (20 min)**: Track who owes whom
4. **Debt Simplification (25 min)**: Minimize transactions algorithm
5. **Show Balances (10 min)**: Display all debts

### Key Classes
```java
class User {
    String userId;
    String name;
}

class Expense {
    String expenseId;
    User paidBy;
    double amount;
    List<User> participants;
    SplitType splitType;
    Map<User, Double> splits;
}

class ExpenseManager {
    List<User> users;
    List<Expense> expenses;
    Map<String, Map<String, Double>> balances; // user1 -> {user2: amount}
    
    void addExpense(Expense expense);
    Map<String, Double> getBalances(String userId);
    List<Transaction> simplifyDebts();
}
```

### Edge Cases
- User not in participants list
- Negative amounts
- Zero amount expenses
- Circular debts
- Single participant expense

---

## 4. Design a Tic-Tac-Toe with AI

### Problem Statement
Implement a Tic-Tac-Toe game for two players (human vs AI). Support move validation, win detection, and an AI opponent using minimax algorithm.

### Time: 90 minutes

### Core Features (Must Have)
- 3x3 game board
- Two players (human and AI)
- Move validation
- Win/draw detection
- AI moves using minimax

### Nice-to-Have Features
- Different AI difficulty levels
- Game history
- Undo move
- Variable board size

### Approach
1. **Board & Game State (15 min)**: Board representation, state management
2. **Move Validation (10 min)**: Check valid moves, update board
3. **Win Detection (15 min)**: Check rows, columns, diagonals
4. **Minimax Algorithm (30 min)**: Implement AI decision making
5. **Game Loop (15 min)**: Alternate turns, handle game end
6. **Testing (5 min)**: Test win conditions, AI moves

### Key Classes
```java
class Board {
    char[][] grid;
    boolean makeMove(int row, int col, char player);
    boolean isWinner(char player);
    boolean isFull();
    List<Point> getAvailableMoves();
}

class Game {
    Board board;
    char currentPlayer;
    boolean gameOver;
    
    void playMove(int row, int col);
    void aiMove();
    int minimax(Board board, boolean isMaximizing);
}
```

### Edge Cases
- Invalid move (out of bounds, occupied)
- Game already finished
- AI always wins or draws (perfect play)
- Board full with no winner

---

## 5. Design a Logging Framework

### Problem Statement
Implement a logging framework that supports different log levels (DEBUG, INFO, WARN, ERROR), multiple appenders (Console, File), and log formatting.

### Time: 90 minutes

### Core Features (Must Have)
- Log levels (DEBUG, INFO, WARN, ERROR)
- Console appender
- File appender
- Log formatting (timestamp, level, message)
- Singleton logger instance

### Nice-to-Have Features
- Multiple appenders
- Log rotation
- Async logging
- Custom formatters
- Log filtering by level

### Approach
1. **Logger Class (20 min)**: Singleton, log methods
2. **Log Levels (10 min)**: Enum, level comparison
3. **Appenders (25 min)**: Interface, Console, File implementations
4. **Formatter (15 min)**: Format log messages
5. **Integration (15 min)**: Wire everything together
6. **Testing (5 min)**: Test different levels and appenders

### Key Classes
```java
enum LogLevel {
    DEBUG, INFO, WARN, ERROR
}

interface Appender {
    void append(String message);
}

class Logger {
    private static Logger instance;
    LogLevel level;
    List<Appender> appenders;
    Formatter formatter;
    
    void debug(String message);
    void info(String message);
    void warn(String message);
    void error(String message);
}
```

### Edge Cases
- File write failures
- Concurrent logging
- Log level filtering
- Large log files
- Invalid log levels

---

## 6. Design a Task Scheduler

### Problem Statement
Implement a task scheduler that can schedule tasks to run at specific times or intervals. Support one-time and recurring tasks.

### Time: 90 minutes

### Core Features (Must Have)
- Schedule task at specific time
- Schedule recurring task (interval)
- Execute tasks
- Cancel scheduled tasks
- Thread-safe execution

### Nice-to-Have Features
- Priority queues
- Task dependencies
- Task retry on failure
- Task history

### Approach
1. **Task Interface (10 min)**: Runnable task with execution time
2. **Scheduler Class (25 min)**: Priority queue, scheduling logic
3. **Worker Thread (20 min)**: Execute tasks, handle timing
4. **Recurring Tasks (20 min)**: Reschedule after execution
5. **Cancellation (10 min)**: Remove tasks from queue
6. **Testing (5 min)**: Test scheduling, execution, cancellation

### Key Classes
```java
interface Task {
    void execute();
    long getNextExecutionTime();
}

class ScheduledTask {
    Task task;
    long executionTime;
    long interval; // 0 for one-time
}

class TaskScheduler {
    PriorityQueue<ScheduledTask> queue;
    Thread workerThread;
    
    void schedule(Task task, long delay);
    void scheduleRecurring(Task task, long interval);
    void cancel(String taskId);
}
```

### Edge Cases
- Past execution time
- Zero or negative intervals
- Task execution throws exception
- Scheduler shutdown
- Concurrent scheduling

---

## 7. Design API Integration with Multiple Downstream Services

### Problem Statement
Implement an API that makes multiple calls to downstream services. Handle errors, implement retries, parallelize independent calls, and ensure proper error handling.

### Time: 90 minutes

### Core Features (Must Have)
- Make multiple downstream service calls
- Handle errors gracefully
- Implement retry logic with exponential backoff
- Parallelize independent calls
- Return aggregated response
- Handle partial failures

### Nice-to-Have Features
- Circuit breaker pattern
- Timeout handling
- Request/response logging
- Metrics collection

### Approach
1. **Design Service Interface (10 min)**: Define service client interfaces
2. **Implement Retry Logic (20 min)**: Exponential backoff, max retries
3. **Parallel Execution (20 min)**: Use threads/async for independent calls
4. **Error Handling (20 min)**: Handle timeouts, failures, partial responses
5. **Aggregation (15 min)**: Combine responses from multiple services
6. **Testing (5 min)**: Test error scenarios, timeouts, retries

### Key Classes
```java
interface DownstreamService {
    Response call(Request request);
}

class ServiceClient {
    Response callWithRetry(Request request, int maxRetries);
    Response callWithTimeout(Request request, Duration timeout);
}

class AggregatorService {
    AggregatedResponse callMultipleServices(List<ServiceRequest> requests);
    void parallelizeCalls(List<ServiceRequest> requests);
}
```

### Edge Cases
- All services fail
- Partial service failures
- Timeout scenarios
- Network errors
- Invalid responses
- Concurrent request handling

---

## 8. Debug Round Robin Algorithm

### Problem Statement
Given an implementation of the round-robin algorithm with unit tests, identify and fix bugs in both the implementation and tests to ensure all tests pass.

### Time: 60 minutes

### Core Features (Must Have)
- Understand round-robin algorithm
- Identify bugs in implementation
- Fix implementation bugs
- Identify and fix test bugs
- Ensure all tests pass

### Approach
1. **Understand Algorithm (10 min)**: Review round-robin logic
2. **Run Tests (5 min)**: See which tests fail
3. **Identify Bugs (20 min)**: Debug implementation and tests
4. **Fix Implementation (15 min)**: Correct algorithm bugs
5. **Fix Tests (10 min)**: Correct test expectations if needed

### Common Bugs to Look For
- Index out of bounds
- Incorrect next index calculation
- Edge cases (empty list, single element)
- Thread safety issues
- State management errors

### Edge Cases
- Empty task list
- Single task
- All tasks completed
- Concurrent access
- Task removal during iteration

---

## 📝 Practice Strategy

1. **Time Box Features**: Allocate time for each feature
2. **Start with Core**: Get basic version working first
3. **Incremental Development**: Add features one by one
4. **Test Frequently**: Verify after each feature
5. **Handle Errors**: Add validation and error handling
6. **Code Quality**: Write clean, readable code even under time pressure

---

## 🔗 Related Resources

- [Feature-Rich Problems](../Feature-Rich/Questions.md)
- [LLD Questions](../../01-LLD-Questions/)
- [Code Structure Best Practices](../../05-Resources/Code-Structure.md)

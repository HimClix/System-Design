# Behavioral Design Pattern Questions

Behavioral patterns are concerned with algorithms and the assignment of responsibilities between objects.

## 1. Design a Stock Price Alert System (Observer Pattern)

### Problem Statement
Design a stock trading system where users can subscribe to stock price alerts. When a stock price crosses a threshold, all subscribed users should be notified. Support multiple notification channels (Email, SMS, Push).

### Why This Question?
- **Relevance**: Observer pattern is fundamental for event-driven systems. Common in UI frameworks, pub-sub systems, and reactive programming.
- **Real-World**: Stock trading apps, social media feeds, and notification systems use observer pattern extensively.
- **Pattern**: Observer defines one-to-many dependency between objects. When one object changes state, all dependents are notified.

### Design Pattern: Observer
Observer defines one-to-many dependency between objects. When subject changes state, all observers are notified and updated automatically.

### Key Entities
- `Stock`: Subject being observed
- `StockObserver`: Observer interface
- `EmailAlert`, `SMSAlert`: Concrete observers
- `StockPriceService`: Manages stock prices and notifies observers
- `Alert`: Represents user's alert criteria

### Approach
1. Define `Observer` interface with `update()` method
2. Define `Subject` interface with `attach()`, `detach()`, `notify()`
3. `Stock` implements `Subject`, maintains list of observers
4. Create concrete observers for each notification channel
5. When price changes, subject notifies all observers
6. Support multiple alert criteria per user

### Edge Cases
- Duplicate notifications
- Observer unsubscribing during notification
- High-frequency price updates (throttling)
- Failed notifications and retries

---

## 2. Design a Vending Machine (State Pattern)

### Problem Statement
Design a vending machine that handles different states (Idle, HasMoney, Dispensing, OutOfStock). The machine should transition between states based on user actions and inventory.

### Why This Question?
- **Relevance**: State pattern is essential for state machines. Common in game development, workflow engines, and embedded systems.
- **Real-World**: ATMs, vending machines, traffic lights, and order processing systems use state machines.
- **Pattern**: State allows object to alter behavior when internal state changes. Object appears to change its class.

### Design Pattern: State
State allows object to alter behavior when internal state changes. Encapsulates state-specific behavior in separate classes.

### Key Entities
- `VendingMachineState`: State interface
- `IdleState`, `HasMoneyState`, `DispensingState`, `OutOfStockState`: Concrete states
- `VendingMachine`: Context maintaining current state
- `Product`: Items in the machine

### Approach
1. Define `State` interface with methods for all possible actions
2. Create concrete state classes implementing interface
3. Each state handles actions differently
4. States transition to other states based on conditions
5. Context (VendingMachine) delegates to current state
6. State transitions are explicit and controlled

### Edge Cases
- Invalid state transitions
- Concurrent access to state machine
- Partial operations (money inserted but product unavailable)
- State persistence across restarts

---

## 3. Design a Payment Processing System (Strategy Pattern)

### Problem Statement
Design a payment processing system that supports multiple payment strategies (Credit Card, Debit Card, UPI, Wallet). The system should allow selecting payment method at runtime and easily adding new payment methods.

### Why This Question?
- **Relevance**: Strategy pattern enables runtime algorithm selection. Common in payment systems, sorting algorithms, and validation rules.
- **Real-World**: E-commerce platforms support multiple payment methods. Strategy pattern allows switching between them seamlessly.
- **Pattern**: Strategy defines family of algorithms, encapsulates each, and makes them interchangeable.

### Design Pattern: Strategy
Strategy defines family of algorithms, encapsulates each one, and makes them interchangeable. Lets algorithm vary independently from clients.

### Key Entities
- `PaymentStrategy`: Strategy interface
- `CreditCardPayment`, `UPIPayment`, `WalletPayment`: Concrete strategies
- `PaymentProcessor`: Context using strategy
- `PaymentRequest`: Input for payment processing

### Approach
1. Define `PaymentStrategy` interface with `processPayment()` method
2. Create concrete strategy classes for each payment method
3. `PaymentProcessor` contains reference to strategy
4. Client selects strategy at runtime
5. Processor delegates to selected strategy
6. Support strategy selection based on user preference or availability

### Edge Cases
- Payment method unavailable
- Transaction failures and retries
- Different validation rules per method
- Refund handling per strategy

---

## 4. Design a Command Queue System (Command Pattern)

### Problem Statement
Design a system that can queue, execute, undo, and replay operations. Support operations like create, update, delete on a document. Operations should be reversible.

### Why This Question?
- **Relevance**: Command pattern enables undo/redo, queuing, and logging. Essential in editors, transaction systems, and macro recording.
- **Real-World**: Text editors (undo/redo), database transactions, and job queues use command pattern.
- **Pattern**: Command encapsulates request as object, allowing parameterization, queuing, logging, and undo operations.

### Design Pattern: Command
Command encapsulates request as object, allowing parameterization of clients, queuing requests, logging, and undo operations.

### Key Entities
- `Command`: Command interface with `execute()` and `undo()`
- `CreateCommand`, `UpdateCommand`, `DeleteCommand`: Concrete commands
- `CommandInvoker`: Executes and manages command queue
- `Document`: Receiver object being operated on
- `CommandHistory`: Maintains history for undo/redo

### Approach
1. Define `Command` interface with `execute()` and `undo()`
2. Create concrete command classes encapsulating operations
3. Commands store receiver and operation parameters
4. `CommandInvoker` executes commands and maintains history
5. Support command queuing and batch execution
6. Implement undo by storing inverse operations

### Edge Cases
- Undo when no history available
- Nested command execution
- Command failures and rollback
- Memory management for command history

---

## 5. Design a Workflow Engine (Template Method Pattern)

### Problem Statement
Design a workflow engine that processes different types of orders (Physical Product, Digital Product, Service). Each order type has similar steps (validate, process payment, fulfill, send notification) but with different implementations.

### Why This Question?
- **Relevance**: Template Method defines algorithm skeleton. Common in frameworks, workflow engines, and data processing pipelines.
- **Real-World**: Order processing, data pipelines, and build systems use template method pattern.
- **Pattern**: Template Method defines algorithm skeleton, letting subclasses override specific steps.

### Design Pattern: Template Method
Template Method defines algorithm skeleton in method, deferring some steps to subclasses. Lets subclasses redefine certain steps without changing algorithm structure.

### Key Entities
- `OrderProcessor`: Abstract class with template method
- `PhysicalOrderProcessor`, `DigitalOrderProcessor`: Concrete subclasses
- `Order`: Base order class
- `WorkflowEngine`: Orchestrates order processing

### Approach
1. Create abstract `OrderProcessor` with template method `processOrder()`
2. Template method calls abstract methods for each step
3. Define abstract methods: `validate()`, `processPayment()`, `fulfill()`, `notify()`
4. Create concrete subclasses implementing specific steps
5. Common logic stays in template method
6. Subclasses only override necessary steps

### Edge Cases
- Step failures and error handling
- Conditional steps (some orders skip certain steps)
- Parallel step execution
- Workflow versioning

---

## 6. Design a Request Handler Chain (Chain of Responsibility)

### Problem Statement
Design an HTTP request processing system with multiple handlers (Authentication, Authorization, Rate Limiting, Validation, Business Logic). Each handler should process request and pass to next handler or stop processing.

### Why This Question?
- **Relevance**: Chain of Responsibility is fundamental in middleware systems. Common in web frameworks, logging, and exception handling.
- **Real-World**: Express.js middleware, Spring Security filters, and servlet filters use chain of responsibility.
- **Pattern**: Chain of Responsibility passes request along chain of handlers until one handles it.

### Design Pattern: Chain of Responsibility
Chain of Responsibility passes request along chain of handlers. Each handler decides to process request or pass to next handler.

### Key Entities
- `RequestHandler`: Handler interface with `handle()` method
- `AuthHandler`, `RateLimitHandler`, `ValidationHandler`: Concrete handlers
- `Request`: Object being processed
- `HandlerChain`: Manages chain of handlers

### Approach
1. Define `RequestHandler` interface with `handle()` and `setNext()`
2. Each handler maintains reference to next handler
3. Handler processes request or passes to next
4. Build chain by linking handlers
5. Start processing from first handler
6. Support early termination on failure

### Edge Cases
- Handler not found (end of chain)
- Circular handler references
- Handler ordering matters
- Partial processing failures

---

## 7. Design a Chat Application (Mediator Pattern)

### Problem Statement
Design a chat application where multiple users can send messages. Users shouldn't know about each other directly. A central mediator should route messages between users.

### Why This Question?
- **Relevance**: Mediator reduces coupling between components. Common in UI frameworks, chat systems, and event buses.
- **Real-World**: Slack, WhatsApp, and UI frameworks use mediator pattern for component communication.
- **Pattern**: Mediator defines how set of objects interact. Promotes loose coupling by preventing objects from referring to each other.

### Design Pattern: Mediator
Mediator defines how set of objects interact. Promotes loose coupling by keeping objects from referring to each other explicitly.

### Key Entities
- `ChatMediator`: Mediator interface
- `ChatRoom`: Concrete mediator
- `User`: Colleague class
- `Message`: Data being exchanged

### Approach
1. Define `Mediator` interface with methods for communication
2. Create `ChatRoom` implementing mediator
3. `User` classes don't reference each other, only mediator
4. Users send messages through mediator
5. Mediator routes messages to appropriate recipients
6. Support group chats, private messages, broadcasting

### Edge Cases
- User offline handling
- Message delivery failures
- Large group chats (performance)
- Message ordering and timestamps

---

## 8. Design a Text Editor with Undo/Redo (Memento Pattern)

### Problem Statement
Design a text editor that supports undo/redo functionality. The editor should be able to save its state and restore it later without exposing internal structure.

### Why This Question?
- **Relevance**: Memento enables state saving and restoration. Common in editors, games, and configuration management.
- **Real-World**: Text editors, IDEs, and games use memento for undo/redo and checkpoints.
- **Pattern**: Memento captures and externalizes object's internal state without violating encapsulation.

### Design Pattern: Memento
Memento captures and externalizes object's internal state. Allows object to be restored to previous state without violating encapsulation.

### Key Entities
- `Editor`: Originator (object whose state is saved)
- `EditorMemento`: Memento (stores editor state)
- `EditorHistory`: Caretaker (manages mementos)
- `EditorState`: State being saved

### Approach
1. `Editor` creates memento before state changes
2. `EditorMemento` stores editor's internal state
3. `EditorHistory` maintains stack of mementos
4. Undo: restore state from memento
5. Redo: maintain forward history
6. Limit history size for memory management

### Edge Cases
- Memory limits for history
- Partial state restoration
- Concurrent edits
- State serialization for persistence

---

## 9. Design a Traffic Signal Control System (State Pattern)

### Problem Statement
Design a traffic signal system that manages multiple intersections, handles different traffic patterns, and coordinates signals. The system should support different states for traffic lights and adapt timing based on traffic.

### Why This Question?
- **Relevance**: State pattern is essential for traffic management systems. Demonstrates complex state transitions and coordination.
- **Real-World**: Traffic lights, intersection management, and smart traffic systems use state machines extensively.
- **Pattern**: State pattern for traffic light states, Observer for traffic monitoring, Strategy for timing algorithms.

### Design Pattern: State
State allows object to alter behavior when internal state changes. Traffic lights have clear states (Red, Yellow, Green) with defined transitions.

### Key Entities
- `TrafficLight`: Individual traffic light with states
- `TrafficLightState`: State interface (Red, Yellow, Green)
- `Intersection`: Manages multiple traffic lights
- `TrafficController`: Coordinates signals across intersections
- `TrafficSensor`: Monitors traffic flow
- `TimingStrategy`: Different timing algorithms

### Approach
1. Define `TrafficLightState` interface with transition methods
2. Create concrete states: RedState, YellowState, GreenState
3. Each state handles timing and transitions
4. Use Observer pattern for traffic monitoring
5. Use Strategy pattern for different timing algorithms
6. Coordinate multiple intersections for smooth traffic flow

### Edge Cases
- Emergency vehicle priority (interrupt normal cycle)
- Pedestrian crossing requests
- Power failure and recovery
- Network partition between intersections
- Concurrent state changes

---

## 10. Design a Task Management System (State, Observer, Command Patterns)

### Problem Statement
Design a task management system with tasks, assignments, priorities, and status tracking. Support task dependencies, notifications, and undo operations.

### Why This Question?
- **Relevance**: Task management is common in productivity tools. Demonstrates multiple behavioral patterns working together.
- **Real-World**: Trello, Asana, Jira use similar patterns for task management.
- **Pattern**: State for task status, Observer for notifications, Command for undo operations.

### Design Pattern: State, Observer, Command
Multiple patterns work together: State manages task lifecycle, Observer notifies on changes, Command enables undo.

### Key Entities
- `Task`: Individual task with status
- `TaskState`: Task states (Todo, InProgress, Done, Blocked)
- `User`: System user
- `TaskObserver`: Notifications for task changes
- `TaskCommand`: Command interface for operations
- `TaskDependency`: Dependencies between tasks

### Approach
1. Model task states with State pattern
2. Use Observer pattern for status change notifications
3. Implement Command pattern for undoable operations
4. Handle task dependencies and circular dependency detection
5. Support priorities and due dates
6. Implement task assignment and reassignment

### Edge Cases
- Circular task dependencies
- Task assignment to multiple users
- Concurrent task updates
- Task deletion with dependencies
- Overdue task handling

---

## 11. Design a Pub-Sub System (Observer Pattern)

### Problem Statement
Design a publish-subscribe system where publishers send messages to topics and subscribers receive messages from subscribed topics. Support multiple subscribers per topic and message persistence.

### Why This Question?
- **Relevance**: Pub-Sub is fundamental for event-driven systems. Demonstrates Observer pattern at scale.
- **Real-World**: Message queues, event buses, and notification systems use pub-sub extensively.
- **Pattern**: Observer pattern extended for distributed systems with topics and subscriptions.

### Design Pattern: Observer
Observer defines one-to-many dependency. In pub-sub, topics are subjects and subscribers are observers.

### Key Entities
- `Topic`: Message topic/channel
- `Publisher`: Publishes messages to topics
- `Subscriber`: Subscribes to topics and receives messages
- `Message`: Message content with metadata
- `MessageBroker`: Manages topics and message routing
- `Subscription`: Subscription relationship

### Approach
1. Define `Topic` as subject with subscribe/unsubscribe methods
2. `Subscriber` implements observer interface
3. Publisher sends messages to topic
4. Topic notifies all subscribers
5. Support message persistence and delivery guarantees
6. Handle subscriber failures and retries

### Edge Cases
- Subscriber offline (queue messages)
- Message delivery failures
- Multiple subscribers for same topic
- Message ordering guarantees
- Topic deletion with active subscriptions

---

## 12. Design a Coffee Vending Machine (State Pattern)

### Problem Statement
Design a coffee vending machine that dispenses different types of coffee, handles payment, and manages inventory. The machine should support multiple coffee types and payment methods.

### Why This Question?
- **Relevance**: State pattern is essential for vending machines. Demonstrates state transitions and inventory management.
- **Real-World**: Coffee vending machines are common. Similar to general vending machines but with coffee-specific features.
- **Pattern**: State pattern for machine states, Strategy for payment methods, Factory for coffee types.

### Design Pattern: State
State allows object to alter behavior when internal state changes. Coffee machine has clear states (Idle, Payment, Dispensing, OutOfStock).

### Key Entities
- `CoffeeMachine`: Main machine
- `CoffeeMachineState`: Machine states
- `CoffeeType`: Different coffee types (Espresso, Latte, Cappuccino)
- `Payment`: Payment processing
- `Inventory`: Coffee ingredients inventory
- `Recipe`: Coffee recipe

### Approach
1. Model states: Idle, Payment, Dispensing, OutOfStock, Maintenance
2. Implement payment: Accept coins/card, validate payment
3. Select coffee type: Choose from available types
4. Check inventory: Verify ingredients available
5. Dispense coffee: Follow recipe, update inventory
6. Handle errors: Insufficient payment, out of ingredients

### Edge Cases
- Insufficient payment
- Ingredient shortage
- Payment method failure
- Coffee dispensing failure
- Machine maintenance mode

---

## 13. Design an LRU Cache (Strategy Pattern)

### Problem Statement
Design a Least Recently Used (LRU) cache with O(1) get and put operations. Support fixed capacity and evict least recently used items when full.

### Why This Question?
- **Relevance**: Caching is fundamental for performance. LRU is a common eviction strategy.
- **Real-World**: Operating systems, databases, and web servers use LRU caching.
- **Pattern**: Strategy pattern for eviction policies, can be extended with other strategies (LFU, FIFO).

### Design Pattern: Strategy
Strategy pattern for eviction policy. LRU is one strategy, system can support multiple eviction strategies.

### Key Entities
- `Cache`: Main cache interface
- `LRUCache`: LRU implementation
- `EvictionPolicy`: Strategy interface
- `LRUEvictionPolicy`: Concrete strategy
- `CacheNode`: Node in doubly linked list
- `HashMap`: For O(1) lookup

### Approach
1. Use HashMap for O(1) key lookup
2. Use doubly linked list to track access order
3. On get: Move node to front (most recently used)
4. On put: Add to front, evict from end if capacity exceeded
5. Support thread-safe operations
6. Make eviction policy pluggable (Strategy pattern)

### Edge Cases
- Cache at capacity (eviction needed)
- Concurrent access (thread safety)
- Cache miss (key not found)
- Cache hit (key found)
- Empty cache operations

---

## 📝 Practice Tips

1. **Identify Responsibilities**: Behavioral patterns are about who does what
2. **Communication Patterns**: Understand how objects communicate
3. **Algorithm Encapsulation**: Patterns help encapsulate algorithms
4. **Flexibility**: Behavioral patterns increase flexibility and reusability
5. **Real-World Mapping**: Relate to frameworks and libraries you use

---

## 🔗 Related Resources

- [Observer vs Pub-Sub](../Design-Patterns-Overview.md#observer-vs-pubsub)
- [State Machine Design](../Design-Patterns-Overview.md#state-machines)
- [Strategy vs Factory](../Design-Patterns-Overview.md#strategy-vs-factory)

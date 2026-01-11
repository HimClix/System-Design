# Creational Design Pattern Questions

Creational patterns provide object creation mechanisms that increase flexibility and reuse of existing code.

## 1. Design a Logger System (Singleton Pattern)

### Problem Statement
Design a logging system that ensures only one instance exists throughout the application lifecycle. The logger should support different log levels (DEBUG, INFO, WARN, ERROR) and write logs to a file.

### Why This Question?
- **Relevance**: Logging is fundamental in production systems. Interviewers test your understanding of resource management and thread safety.
- **Real-World**: Every production application needs centralized logging. Singleton ensures consistent logging behavior.
- **Pattern**: Demonstrates Singleton pattern with thread-safety considerations.

### Design Pattern: Singleton
Singleton ensures a class has only one instance and provides global access. Critical for shared resources like loggers, database connections, or configuration managers.

### Key Entities
- `Logger`: Singleton class with private constructor
- `LogLevel`: Enum (DEBUG, INFO, WARN, ERROR)
- `FileHandler`: Handles file writing operations

### Approach
1. Make constructor private to prevent direct instantiation
2. Provide static method `getInstance()` for access
3. Implement thread-safe initialization (double-checked locking or enum)
4. Support different log levels with appropriate methods
5. Handle file I/O operations safely

### Edge Cases
- Thread safety in multi-threaded environments
- File write failures
- Log rotation when file size exceeds limit
- Concurrent log writes

---

## 2. Design a Notification System (Factory Method Pattern)

### Problem Statement
Design a notification system that can send notifications via different channels (Email, SMS, Push) based on user preferences. The system should be easily extensible to add new notification types.

### Why This Question?
- **Relevance**: Demonstrates extensibility and open-closed principle. Common in microservices architecture.
- **Real-World**: Modern applications support multiple notification channels. Factory pattern allows adding new types without modifying existing code.
- **Pattern**: Factory Method pattern for creating objects without specifying exact classes.

### Design Pattern: Factory Method
Factory Method provides an interface for creating objects, letting subclasses decide which class to instantiate. Promotes loose coupling and extensibility.

### Key Entities
- `Notification`: Abstract base class/interface
- `EmailNotification`, `SMSNotification`, `PushNotification`: Concrete implementations
- `NotificationFactory`: Creates appropriate notification instances
- `NotificationService`: Orchestrates notification sending

### Approach
1. Define `Notification` interface with `send()` method
2. Create concrete implementations for each channel
3. Implement `NotificationFactory` with factory method
4. Use factory to create instances based on type
5. Support user preferences for channel selection

### Edge Cases
- Invalid notification type
- Failed delivery (retry mechanism)
- Rate limiting per channel
- User preferences not set

---

## 3. Design a Query Builder (Builder Pattern)

### Problem Statement
Design a SQL query builder that allows constructing complex queries step by step. The builder should support SELECT, WHERE, JOIN, ORDER BY, and LIMIT clauses.

### Why This Question?
- **Relevance**: Builders are common in ORMs and database libraries. Tests understanding of fluent interfaces and object construction.
- **Real-World**: Libraries like Hibernate, SQLAlchemy use builder patterns for query construction.
- **Pattern**: Builder pattern for constructing complex objects step by step.

### Design Pattern: Builder
Builder separates construction of complex objects from their representation. Allows same construction process to create different representations.

### Key Entities
- `QueryBuilder`: Builder class with fluent methods
- `Query`: Final query object
- `QueryDirector`: Optional director for common query patterns

### Approach
1. Create `QueryBuilder` with methods for each clause
2. Each method returns `this` for method chaining
3. `build()` method constructs final `Query` object
4. Validate query completeness before building
5. Support optional clauses (WHERE, JOIN, etc.)

### Edge Cases
- Invalid query combinations
- Missing required clauses
- SQL injection prevention
- Empty result sets

---

## 4. Design a Document Cloning System (Prototype Pattern)

### Problem Statement
Design a system for creating copies of complex document objects (with nested structures) efficiently. The system should support deep copying and shallow copying.

### Why This Question?
- **Relevance**: Prototype pattern is crucial for performance when object creation is expensive. Common in document editors, game development.
- **Real-World**: Google Docs, Microsoft Word use cloning for templates and document duplication.
- **Pattern**: Prototype pattern for creating objects by cloning existing instances.

### Design Pattern: Prototype
Prototype creates objects by cloning existing instances rather than creating new ones from scratch. Useful when object creation is expensive.

### Key Entities
- `Document`: Prototype interface with `clone()` method
- `TextDocument`, `SpreadsheetDocument`: Concrete prototypes
- `DocumentManager`: Manages document prototypes and cloning

### Approach
1. Implement `Cloneable` interface or custom `clone()` method
2. Support both shallow and deep copy
3. Handle nested object references correctly
4. Maintain prototype registry for common templates
5. Ensure cloned objects are independent

### Edge Cases
- Circular references in nested structures
- Memory management for deep copies
- Thread safety during cloning
- Handling null references

---

## 5. Design a Database Connection Pool (Abstract Factory Pattern)

### Problem Statement
Design a database connection pool system that supports multiple database types (MySQL, PostgreSQL, MongoDB). Each database type should have its own connection factory, but the client code should work with a unified interface.

### Why This Question?
- **Relevance**: Abstract Factory is essential for systems supporting multiple implementations. Common in enterprise applications.
- **Real-World**: ORMs like Hibernate, SQLAlchemy abstract database differences using factory patterns.
- **Pattern**: Abstract Factory provides interface for creating families of related objects.

### Design Pattern: Abstract Factory
Abstract Factory provides interface for creating families of related objects without specifying concrete classes. Useful when system needs to support multiple platforms or implementations.

### Key Entities
- `ConnectionFactory`: Abstract factory interface
- `MySQLConnectionFactory`, `PostgreSQLConnectionFactory`: Concrete factories
- `Connection`: Abstract product interface
- `MySQLConnection`, `PostgreSQLConnection`: Concrete products
- `ConnectionPool`: Manages connection lifecycle

### Approach
1. Define abstract `ConnectionFactory` interface
2. Create concrete factories for each database type
3. Define abstract `Connection` interface
4. Implement database-specific connections
5. Use factory to create appropriate connection types
6. Implement pooling logic for connection reuse

### Edge Cases
- Connection timeout handling
- Maximum pool size limits
- Connection health checks
- Database failover scenarios

---

## 6. Design a Logging Framework (Singleton Pattern)

### Problem Statement
Design a logging framework that supports different log levels (DEBUG, INFO, WARN, ERROR), multiple appenders (Console, File, Database), and log formatting. The system should ensure only one logger instance exists.

### Why This Question?
- **Relevance**: Logging is fundamental in production systems. Demonstrates Singleton pattern with thread-safety considerations.
- **Real-World**: Every production application needs centralized logging. Singleton ensures consistent logging behavior.
- **Pattern**: Demonstrates Singleton pattern with extensibility for appenders and formatters.

### Design Pattern: Singleton
Singleton ensures a class has only one instance and provides global access. Critical for shared resources like loggers.

### Key Entities
- `Logger`: Singleton class with private constructor
- `LogLevel`: Enum (DEBUG, INFO, WARN, ERROR)
- `Appender`: Interface for different output destinations
- `ConsoleAppender`, `FileAppender`, `DatabaseAppender`: Concrete appenders
- `Formatter`: Interface for log message formatting

### Approach
1. Make constructor private to prevent direct instantiation
2. Provide static method `getInstance()` for access
3. Implement thread-safe initialization (double-checked locking or enum)
4. Support different log levels with appropriate methods
5. Use Strategy pattern for different formatters
6. Use Factory pattern for creating appenders

### Edge Cases
- Thread safety in multi-threaded environments
- File write failures
- Log rotation when file size exceeds limit
- Concurrent log writes
- Async logging for performance

---

## 📝 Practice Tips

1. **Start Simple**: Begin with basic Singleton, then add complexity
2. **Consider Thread Safety**: Most creational patterns need thread-safe implementations
3. **Think Extensibility**: How would you add new types without breaking existing code?
4. **Memory Management**: Consider object lifecycle and resource cleanup
5. **Test Your Design**: Think about how you would unit test your implementation

---

## 🔗 Related Resources

- [Singleton Pattern Deep Dive](../Design-Patterns-Overview.md#singleton)
- [Factory vs Abstract Factory](../Design-Patterns-Overview.md#factory-patterns)
- [Builder Pattern Examples](../Design-Patterns-Overview.md#builder)

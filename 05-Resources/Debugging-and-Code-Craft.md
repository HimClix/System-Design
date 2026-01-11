# Debugging and Code Craft

This document covers debugging skills and code quality practices commonly tested in SDE2 backend interviews.

## 🐛 Debugging Skills

### Common Debugging Scenarios

#### 1. Round Robin Algorithm Debugging

**Problem**: Given an implementation of round-robin algorithm with unit tests, identify and fix bugs.

**Common Bugs to Look For**:
- Index out of bounds errors
- Incorrect next index calculation
- Edge cases (empty list, single element)
- Thread safety issues
- State management errors
- Off-by-one errors

**Debugging Approach**:
1. Run all tests to see failures
2. Understand expected behavior
3. Trace through code execution
4. Identify logical errors
5. Fix implementation bugs
6. Fix test bugs if expectations are wrong
7. Verify all tests pass

**Example Issues**:
```java
// Bug: Index not wrapping correctly
int nextIndex = (currentIndex + 1) % tasks.size();
// Should handle empty list case

// Bug: Not resetting to start
if (nextIndex >= tasks.size()) {
    nextIndex = 0; // Should use modulo instead
}
```

---

#### 2. API Integration Debugging

**Problem**: Debug API that calls multiple downstream services with errors.

**Common Issues**:
- Timeout handling
- Error propagation
- Retry logic bugs
- Response parsing errors
- Concurrent request handling
- Memory leaks in connection pooling

**Debugging Checklist**:
- [ ] Check network connectivity
- [ ] Verify request format
- [ ] Check response parsing
- [ ] Verify error handling
- [ ] Test timeout scenarios
- [ ] Check for race conditions
- [ ] Verify resource cleanup

---

#### 3. Concurrency Bugs

**Common Concurrency Issues**:
- Race conditions
- Deadlocks
- Thread safety violations
- Shared state corruption
- Lost updates

**Debugging Techniques**:
- Use thread dumps
- Add logging with thread IDs
- Use synchronization primitives
- Test with multiple threads
- Use thread-safe data structures

---

## 💻 Code Craft Practices

### Code Quality Principles

#### 1. Clean Code

**Principles**:
- **Meaningful Names**: Variables and functions should clearly express intent
- **Small Functions**: Functions should do one thing
- **No Duplication**: DRY (Don't Repeat Yourself)
- **Comments**: Explain why, not what
- **Error Handling**: Handle errors explicitly

**Example**:
```java
// Bad
public void proc(Data d) {
    // Process data
    if (d != null && d.getItems() != null) {
        for (Item i : d.getItems()) {
            // Do something
        }
    }
}

// Good
public void processOrder(Order order) {
    if (order == null || order.isEmpty()) {
        throw new IllegalArgumentException("Order cannot be null or empty");
    }
    
    for (OrderItem item : order.getItems()) {
        processItem(item);
    }
}
```

---

#### 2. Error Handling

**Best Practices**:
- Use specific exception types
- Don't swallow exceptions
- Provide meaningful error messages
- Log errors appropriately
- Handle errors at appropriate level

**Example**:
```java
// Bad
try {
    processPayment();
} catch (Exception e) {
    // Ignore
}

// Good
try {
    processPayment(order);
} catch (PaymentGatewayException e) {
    logger.error("Payment processing failed for order: {}", order.getId(), e);
    throw new PaymentProcessingException("Failed to process payment", e);
}
```

---

#### 3. Testing

**Testing Principles**:
- Write tests before or alongside code
- Test edge cases
- Test error scenarios
- Keep tests simple and focused
- Use meaningful test names

**Example**:
```java
@Test
public void shouldThrowExceptionWhenParkingFullLot() {
    // Given
    ParkingLot lot = new ParkingLot(0); // No spots
    
    // When/Then
    assertThrows(ParkingLotFullException.class, 
        () -> lot.parkVehicle(new Car("ABC123")));
}
```

---

#### 4. Refactoring

**When to Refactor**:
- Code duplication
- Long methods
- Complex conditionals
- Poor naming
- Tight coupling

**Refactoring Techniques**:
- Extract method
- Extract variable
- Rename
- Move method
- Replace conditional with polymorphism

---

## 🔍 Code Review Checklist

### Functionality
- [ ] Code meets requirements
- [ ] Edge cases handled
- [ ] Error scenarios covered
- [ ] Input validation present

### Code Quality
- [ ] Meaningful names
- [ ] Functions are small and focused
- [ ] No code duplication
- [ ] Proper comments
- [ ] Consistent style

### Performance
- [ ] Efficient algorithms
- [ ] No unnecessary operations
- [ ] Proper resource management
- [ ] Memory leaks avoided

### Security
- [ ] Input sanitization
- [ ] SQL injection prevention
- [ ] Authentication/authorization
- [ ] Sensitive data handling

### Testing
- [ ] Unit tests present
- [ ] Edge cases tested
- [ ] Error scenarios tested
- [ ] Tests are maintainable

---

## 🛠️ Debugging Tools and Techniques

### Tools

1. **IDE Debuggers**: Step through code, inspect variables
2. **Logging**: Add strategic log statements
3. **Profilers**: Identify performance bottlenecks
4. **Unit Tests**: Isolate and reproduce bugs
5. **Code Analysis**: Static analysis tools

### Techniques

1. **Binary Search**: Narrow down problem area
2. **Rubber Duck Debugging**: Explain code to someone/something
3. **Code Review**: Fresh eyes catch bugs
4. **Test-Driven Development**: Write tests first
5. **Pair Programming**: Two heads better than one

---

## 📝 Interview Tips

### For Debugging Rounds

1. **Read Carefully**: Understand the problem and code
2. **Run Tests**: See what fails
3. **Trace Execution**: Follow code flow
4. **Check Edge Cases**: Empty inputs, null values
5. **Think Aloud**: Explain your debugging process
6. **Fix Systematically**: Don't make random changes

### For Code Craft Rounds

1. **Write Clean Code**: Even under time pressure
2. **Handle Errors**: Don't ignore error cases
3. **Add Comments**: Explain complex logic
4. **Test Your Code**: At least mentally walk through
5. **Refactor if Time**: Clean up if time permits

---

## 🔗 Related Resources

- [Common Patterns](./Common-Patterns.md)
- [LLD Questions](../01-LLD-Questions/)
- [Machine Coding](../03-Machine-Coding/)

---

**Remember**: Good debugging skills and clean code practices are as important as solving problems. Practice both!

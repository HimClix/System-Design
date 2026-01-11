# Amazon - Low-Level Design Questions

Amazon-specific LLD questions focused on e-commerce and AWS services.

## Common LLD Questions at Amazon

### 1. Design Amazon Shopping Cart

**Problem Statement**: Design a shopping cart system that allows users to add items, update quantities, and persist cart across sessions.

**Why This Question?**
- **Core Amazon Feature**: Shopping cart is fundamental
- **Persistence**: Cart across devices and sessions
- **Business Logic**: Pricing, discounts, inventory

**Key Design Patterns**:
- **State Pattern**: Cart states (active, abandoned, converted)
- **Strategy Pattern**: Different pricing strategies
- **Observer Pattern**: Price change notifications

**Key Entities**:
- `Cart`: Shopping cart
- `CartItem`: Item in cart
- `Product`: Product catalog
- `Pricing`: Price calculation
- `Discount`: Discount rules

**Approach**:
1. Model cart and cart items
2. Add/remove/update items
3. Calculate totals with discounts
4. Persist cart (database, cache)
5. Handle concurrent updates

**Edge Cases**:
- Product price changes
- Product out of stock
- Concurrent cart updates
- Cart expiration
- Discount expiration

---

### 2. Design Amazon Order Management System

**Problem Statement**: Design an order management system that handles order creation, processing, fulfillment, and tracking.

**Why This Question?**
- **Core Amazon System**: Orders are critical
- **State Management**: Complex order lifecycle
- **Integration**: Multiple services involved

**Key Design Patterns**:
- **State Pattern**: Order states (Pending, Confirmed, Shipped, Delivered)
- **Command Pattern**: Order operations
- **Observer Pattern**: Order status notifications

**Key Entities**:
- `Order`: Customer order
- `OrderItem`: Items in order
- `OrderStatus`: Order state
- `Payment`: Payment processing
- `Shipment`: Shipping information

**Approach**:
1. Model order and order items
2. Order state transitions
3. Payment processing
4. Inventory reservation
5. Shipping and tracking

**Edge Cases**:
- Payment failure
- Partial fulfillment
- Order cancellation
- Refund processing
- Concurrent order updates

---

### 3. Design Amazon Product Search

**Problem Statement**: Design a product search system that allows users to search products with filters, sorting, and relevance ranking.

**Why This Question?**
- **Core Feature**: Search is critical for e-commerce
- **Performance**: Fast search across millions of products
- **Relevance**: Ranking products by relevance

**Key Design Patterns**:
- **Strategy Pattern**: Different search algorithms
- **Factory Pattern**: Creating search queries
- **Decorator Pattern**: Adding filters

**Key Entities**:
- `Product`: Product entity
- `SearchQuery`: User search query
- `SearchIndex`: Search index
- `Filter`: Search filters
- `Ranking`: Relevance ranking

**Approach**:
1. Build search index (inverted index)
2. Parse and process queries
3. Apply filters and sorting
4. Rank results by relevance
5. Cache popular searches

**Edge Cases**:
- No results found
- Ambiguous queries
- Large result sets
- Filter combinations
- Search performance

---

### 4. Design Amazon Inventory Management

**Problem Statement**: Design an inventory management system that tracks stock levels, handles reservations, and prevents overselling.

**Why This Question?**
- **Critical System**: Inventory is crucial for e-commerce
- **Concurrency**: Handle concurrent reservations
- **Accuracy**: Prevent overselling

**Key Design Patterns**:
- **State Pattern**: Inventory states
- **Observer Pattern**: Low stock alerts
- **Strategy Pattern**: Different reservation strategies

**Key Entities**:
- `Product`: Product with inventory
- `Inventory`: Stock levels
- `Reservation`: Stock reservation
- `Warehouse`: Storage location
- `StockMovement`: Inventory transactions

**Approach**:
1. Track inventory per product/warehouse
2. Reserve stock for orders
3. Handle stock movements (in/out)
4. Prevent overselling (locking)
5. Low stock alerts

**Edge Cases**:
- Concurrent reservations
- Negative stock prevention
- Reservation expiration
- Stock reconciliation
- Multi-warehouse inventory

---

### 5. Design a Parking Lot

**Problem Statement**: Design a parking lot system that can handle multiple levels, different vehicle sizes, and payment processing.

**Why This Question?**
- **Common Question**: Frequently asked at Amazon
- **Multi-Threading**: Often asked with multi-threading requirements
- **Design Patterns**: Strategy pattern for pricing

**Key Design Patterns**:
- **Strategy Pattern**: Different pricing strategies
- **State Pattern**: Parking spot states

**Key Entities**:
- `ParkingLot`: Main parking lot
- `Level`: Parking level
- `ParkingSpot`: Individual spot
- `Vehicle`: Vehicle types (Motorcycle, Car, Bus)
- `Ticket`: Parking ticket

**Approach**:
1. Model parking lot hierarchy
2. Handle different vehicle sizes
3. Implement parking/unparking logic
4. Calculate fees based on duration
5. Handle multi-threading scenarios

**Edge Cases**:
- Parking lot full
- Invalid vehicle size
- Concurrent parking attempts
- Payment processing
- Ticket validation

---

### 6. Design a Hit Counter/Webpage Visits Counter - Multi-Threaded

**Problem Statement**: Design a hit counter that tracks webpage visits with thread-safe operations.

**Why This Question?**
- **Common Question**: Asked at Amazon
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

### 7. Design Unix "find" command for file search

**Problem Statement**: Design a file search system similar to Unix "find" command with pattern matching.

**Why This Question?**
- **Amazon Question**: Frequently asked
- **File System**: Understanding file system operations
- **Search Algorithms**: Pattern matching

**Key Design Patterns**:
- **Strategy Pattern**: Different search strategies
- **Command Pattern**: Search operations

**Key Entities**:
- `FileSystem`: File system representation
- `SearchCriteria`: Search parameters
- `File`: File entity
- `Directory`: Directory entity

**Approach**:
1. Model file system structure
2. Implement recursive search
3. Pattern matching (wildcards, regex)
4. Filter by criteria (size, date, type)
5. Optimize search performance

**Edge Cases**:
- Large directory trees
- Circular references
- Permission issues
- Pattern matching edge cases
- Performance with deep nesting

---

### 8. Design Pizza Pricing System

**Problem Statement**: Design a pizza pricing system that calculates prices based on base, toppings, and size.

**Why This Question?**
- **Amazon Question**: Asked in interviews
- **Decorator Pattern**: Classic decorator pattern use case
- **Pricing Logic**: Complex pricing rules

**Key Design Patterns**:
- **Decorator Pattern**: Adding toppings
- **Strategy Pattern**: Different pricing strategies

**Key Entities**:
- `Pizza`: Base pizza
- `Topping`: Pizza topping
- `Size`: Pizza size
- `Pricing`: Price calculator

**Approach**:
1. Model pizza and toppings
2. Implement decorator pattern
3. Calculate total price
4. Handle different sizes
5. Apply discounts

**Edge Cases**:
- Multiple toppings
- Size-based pricing
- Discount combinations
- Invalid combinations
- Price calculations

---

### 9. Design Stock Trading Platform Like Zerodha, Groww

**Problem Statement**: Design a stock trading platform with order placement, matching, and portfolio management.

**Why This Question?**
- **Amazon Question**: Asked in interviews
- **Financial Systems**: Transaction handling
- **Real-Time**: Real-time price updates

**Key Design Patterns**:
- **Observer Pattern**: Price updates
- **Strategy Pattern**: Order types
- **Command Pattern**: Trade operations

**Key Entities**:
- `Order`: Trading order
- `Portfolio`: User portfolio
- `Stock`: Stock entity
- `Market`: Stock market
- `Trade`: Executed trade

**Approach**:
1. Model order and portfolio
2. Order matching engine
3. Real-time price updates
4. Portfolio tracking
5. Transaction processing

**Edge Cases**:
- Insufficient balance
- Order cancellation
- Market volatility
- Concurrent orders
- Partial fills

---

## 📝 Amazon Interview Tips

1. **E-commerce Focus**: Understand e-commerce domain
2. **Scale**: Amazon handles massive scale
3. **Distributed Systems**: AWS experience helps
4. **Business Logic**: Complex business rules
5. **Reliability**: High availability critical
---

## 🔗 Related Resources

- [Amazon HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [E-commerce Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#1-design-an-e-commerce-platform-core-components)
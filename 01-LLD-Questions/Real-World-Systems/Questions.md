# Real-World System Design (LLD Perspective)

These problems focus on designing components of larger systems with emphasis on object-oriented design and patterns.

## 1. Design an E-commerce Platform (Core Components)

### Problem Statement
Design core components of an e-commerce platform: Product Catalog, Shopping Cart, Order Management, and Payment Processing. Focus on LLD aspects of these components.

### Why This Question?
- **Frequency**: Very common. Tests ability to design complex business logic.
- **Relevance**: E-commerce is ubiquitous. Demonstrates entity relationships, state management, and transaction handling.
- **Interview Value**: Can focus on specific components or extend with features like recommendations, reviews, inventory.

### Key Design Patterns
- **Factory Pattern**: Creating different product types, order types
- **Strategy Pattern**: Payment methods, shipping strategies, pricing strategies
- **Observer Pattern**: Order status notifications
- **State Pattern**: Order states (Pending, Confirmed, Shipped, Delivered)

### Key Entities
- `Product`: Catalog item with details
- `ProductCategory`: Product categorization
- `ShoppingCart`: User's cart with items
- `CartItem`: Individual item in cart
- `Order`: Customer order
- `OrderItem`: Items in order
- `Payment`: Payment processing
- `Inventory`: Stock management

### Approach
1. **Product Catalog**: Model products with attributes, categories, variants (size, color)
2. **Shopping Cart**: Add/remove items, update quantities, calculate totals
3. **Order Management**: Create order from cart, manage order lifecycle
4. **Payment**: Support multiple payment methods, handle transactions
5. **Inventory**: Track stock, prevent overselling

### Edge Cases
- Concurrent cart updates
- Product out of stock during checkout
- Payment failure after order creation
- Partial order fulfillment
- Order cancellation and refunds
- Price changes between cart and checkout

### Common Extensions
- Product recommendations
- Reviews and ratings
- Wishlist functionality
- Coupon and discount system
- Multi-vendor marketplace
- Subscription products

---

## 2. Design a Social Media Platform (Core Features)

### Problem Statement
Design core features of a social media platform: User Profiles, Posts, Comments, Likes, and News Feed. Focus on relationships and interactions.

### Why This Question?
- **Frequency**: Common. Tests understanding of social graph and feed algorithms.
- **Relevance**: Social platforms are complex. Demonstrates many-to-many relationships, activity streams, and content management.
- **Interview Value**: Can extend with features like stories, groups, messaging, notifications.

### Key Design Patterns
- **Observer Pattern**: News feed updates, notifications
- **Strategy Pattern**: Feed ranking algorithms
- **Composite Pattern**: Nested comments (reply to comments)
- **Factory Pattern**: Different post types (Text, Image, Video)

### Key Entities
- `User`: Platform user with profile
- `Post`: User-generated content
- `Comment`: Comments on posts
- `Like`: Like/reaction to posts/comments
- `Follow`: User following relationships
- `NewsFeed`: Personalized feed for user
- `Activity`: User activities for feed generation

### Approach
1. **User Management**: Profiles, authentication, relationships (follow/following)
2. **Content Creation**: Posts with different types, media attachments
3. **Interactions**: Likes, comments (nested), shares
4. **News Feed**: Generate personalized feed based on follows and engagement
5. **Notifications**: Notify users of interactions

### Edge Cases
- Privacy settings (private accounts, blocked users)
- Content moderation
- Feed ranking (chronological vs algorithmic)
- Large follower counts (performance)
- Concurrent likes/comments
- Deleted posts/comments

### Common Extensions
- Stories (temporary content)
- Groups and pages
- Direct messaging
- Live streaming
- Polls and events
- Hashtags and trending topics

---

## 3. Design a File System

### Problem Statement
Design a file system that supports files and directories with operations like create, read, write, delete, search, and permissions.

### Why This Question?
- **Frequency**: Common. Tests understanding of tree structures and composite pattern.
- **Relevance**: File systems are fundamental. Demonstrates hierarchical data structures and access control.
- **Interview Value**: Can extend with features like symbolic links, file versioning, compression.

### Key Design Patterns
- **Composite Pattern**: Files and directories as tree structure
- **Strategy Pattern**: Different storage strategies, compression strategies
- **Command Pattern**: File operations (create, delete, move)

### Key Entities
- `FileSystemComponent`: Base interface
- `File`: Leaf node (actual file)
- `Directory`: Composite node (contains files/directories)
- `FileSystem`: Root of file system
- `Permission`: Access control (read, write, execute)
- `Metadata`: File metadata (size, created date, modified date)

### Approach
1. **Hierarchy**: Use composite pattern for files and directories
2. **Operations**: Implement create, read, write, delete, search
3. **Permissions**: Model read, write, execute permissions per user/group
4. **Metadata**: Track file size, timestamps, ownership
5. **Path Resolution**: Handle absolute and relative paths

### Edge Cases
- Circular references (symlinks)
- Permission denied
- Disk space limits
- Concurrent file access
- File locking
- Path traversal attacks

### Common Extensions
- Symbolic and hard links
- File versioning
- Compression and encryption
- File search and indexing
- Trash/recycle bin
- File sharing and collaboration

---

## 4. Design a Chat Application

### Problem Statement
Design a chat application supporting one-on-one and group chats with features like message sending, delivery status, typing indicators, and message history.

### Why This Question?
- **Frequency**: Common. Tests real-time communication design.
- **Relevance**: Chat is fundamental in modern apps. Demonstrates messaging patterns, state synchronization, and real-time updates.
- **Interview Value**: Can extend with features like file sharing, voice/video calls, message reactions.

### Key Design Patterns
- **Mediator Pattern**: Chat room mediating between users
- **Observer Pattern**: Real-time message delivery
- **State Pattern**: Message states (Sending, Sent, Delivered, Read)
- **Strategy Pattern**: Different message types (Text, Image, File)

### Key Entities
- `User`: Chat user
- `Chat`: Chat room (one-on-one or group)
- `Message`: Chat message with content and metadata
- `MessageStatus`: Delivery and read status
- `ChatService`: Manages chats and message routing
- `NotificationService`: Push notifications for new messages

### Approach
1. **Chat Management**: Create chats (one-on-one, group), add/remove participants
2. **Messaging**: Send messages, handle different message types
3. **Status Tracking**: Track sent, delivered, read status
4. **Real-time Updates**: Push messages to online users
5. **Message History**: Store and retrieve message history

### Edge Cases
- User offline (queue messages)
- Message delivery failures
- Large group chats (performance)
- Message ordering (out-of-order delivery)
- Concurrent message sending
- Message deletion and editing

### Common Extensions
- File and media sharing
- Voice and video messages
- Message reactions and replies
- End-to-end encryption
- Message search
- Chat backup and restore

---

## 5. Design a Rate Limiter

### Problem Statement
Design a rate limiting system that restricts the number of requests a user or IP can make within a time window. Support different rate limiting strategies.

### Why This Question?
- **Frequency**: Common in system design interviews, also asked in LLD context.
- **Relevance**: Rate limiting is critical for API protection and fair resource usage.
- **Interview Value**: Tests understanding of time-based algorithms and data structures.

### Key Design Patterns
- **Strategy Pattern**: Different rate limiting algorithms (Token Bucket, Sliding Window, Fixed Window)
- **Singleton Pattern**: Rate limiter instance

### Key Entities
- `RateLimiter`: Main rate limiting interface
- `RateLimitStrategy`: Strategy interface
- `TokenBucketLimiter`, `SlidingWindowLimiter`: Concrete strategies
- `RateLimitRule`: Rate limit configuration
- `RateLimitCache`: Storage for tracking requests

### Approach
1. **Token Bucket**: Maintain bucket with tokens, refill at fixed rate
2. **Sliding Window**: Track requests in time windows, slide window
3. **Fixed Window**: Count requests in fixed time windows
4. **Storage**: Use in-memory cache or distributed cache (Redis)
5. **Configuration**: Support different limits per user/IP/endpoint

### Edge Cases
- Distributed rate limiting (multiple servers)
- Burst traffic handling
- Rate limit reset timing
- Memory management for tracking
- Race conditions in concurrent requests

### Common Extensions
- Per-user rate limits
- Per-endpoint rate limits
- Dynamic rate limiting based on load
- Rate limit headers in response
- Rate limit bypass for premium users

---

## 6. Design an Inventory Management System

### Problem Statement
Design an inventory management system that tracks products, stock levels, warehouses, and supports operations like stock updates, reservations, and low stock alerts.

### Why This Question?
- **Frequency**: Common in e-commerce and retail interviews.
- **Relevance**: Inventory management is critical for business operations. Tests entity relationships and state management.
- **Interview Value**: Can extend with features like multi-warehouse, batch tracking, expiration dates.

### Key Design Patterns
- **Observer Pattern**: Low stock alerts, inventory updates
- **Strategy Pattern**: Different inventory valuation methods (FIFO, LIFO, Average)
- **Factory Pattern**: Different product types with different tracking needs

### Key Entities
- `Product`: Inventory item
- `Warehouse`: Storage location
- `Inventory`: Stock level for product in warehouse
- `StockReservation`: Reserved stock for orders
- `StockMovement`: Stock transactions (in, out, transfer)
- `Alert`: Low stock or out of stock alerts

### Approach
1. **Product Management**: Track products with SKU, description, category
2. **Warehouse Management**: Multiple warehouses, location tracking
3. **Stock Tracking**: Current stock, reserved stock, available stock
4. **Stock Operations**: Add stock, remove stock, transfer between warehouses
5. **Reservations**: Reserve stock for orders, release on cancellation
6. **Alerts**: Monitor stock levels, alert on thresholds

### Edge Cases
- Concurrent stock updates (race conditions)
- Negative stock (overselling)
- Stock reservations expiring
- Warehouse capacity limits
- Stock reconciliation
- Batch/expiration date tracking

### Common Extensions
- Multi-warehouse inventory
- Batch and serial number tracking
- Expiration date management
- Automated reordering
- Inventory valuation (FIFO, LIFO)
- Stock transfer between warehouses

---

## 7. Design a Task Management System

### Problem Statement
Design a task management system (like Trello/Asana) with features like task creation, assignment, status tracking, due dates, and task dependencies.

### Why This Question?
- **Frequency**: Common. Tests workflow and state management.
- **Relevance**: Task management is common in productivity tools. Demonstrates relationships, state transitions, and workflow design.
- **Interview Value**: Can extend with features like subtasks, time tracking, notifications, reporting.

### Key Design Patterns
- **State Pattern**: Task states (Todo, In Progress, Done, Blocked)
- **Observer Pattern**: Task assignment and status change notifications
- **Composite Pattern**: Tasks with subtasks
- **Command Pattern**: Task operations with undo

### Key Entities
- `Task`: Individual task
- `User`: System user
- `Project`: Collection of tasks
- `TaskStatus`: Task state
- `TaskDependency`: Dependencies between tasks
- `Assignment`: Task assigned to user
- `Comment`: Comments on tasks

### Approach
1. **Task Management**: Create, update, delete tasks with details
2. **Assignment**: Assign tasks to users, reassign
3. **Status Tracking**: Update task status, track state transitions
4. **Dependencies**: Define task dependencies, validate circular dependencies
5. **Due Dates**: Set and track due dates, overdue alerts
6. **Comments**: Add comments and attachments to tasks

### Edge Cases
- Circular task dependencies
- Task assignment to multiple users
- Task deletion with dependencies
- Overdue task handling
- Concurrent task updates
- Task archiving

### Common Extensions
- Subtasks and task hierarchy
- Time tracking and estimates
- Task templates
- Recurring tasks
- Task search and filtering
- Kanban boards and views
- Task reporting and analytics

---

## 8. Design Stack Overflow

### Problem Statement
Design a Q&A platform like Stack Overflow where users can ask questions, answer questions, upvote/downvote, and comment. Support reputation system and search functionality.

### Why This Question?
- **Frequency**: Common. Tests understanding of voting systems and reputation mechanisms.
- **Relevance**: Q&A platforms are popular. Demonstrates complex interactions between users, questions, and answers.
- **Interview Value**: Can extend with features like badges, tags, moderation, and advanced search.

### Key Design Patterns
- **Observer Pattern**: Notifications for new answers, comments, upvotes
- **Strategy Pattern**: Different reputation calculation strategies
- **Factory Pattern**: Creating different post types (Question, Answer, Comment)

### Key Entities
- `User`: Platform user with reputation
- `Question`: User question with tags
- `Answer`: Answer to a question
- `Comment`: Comments on questions/answers
- `Vote`: Upvote/downvote on posts
- `Tag`: Question tags
- `Reputation`: User reputation system

### Approach
1. **User Management**: Registration, authentication, reputation tracking
2. **Question Management**: Create questions with tags, search questions
3. **Answer Management**: Post answers, mark as accepted
4. **Voting System**: Upvote/downvote questions and answers
5. **Comment System**: Add comments to questions and answers
6. **Reputation System**: Calculate reputation based on votes and accepted answers

### Edge Cases
- Self-voting prevention
- Duplicate questions
- Answer to deleted question
- Reputation calculation edge cases
- Concurrent voting

### Common Extensions
- Badge system
- Question moderation
- Advanced search with filters
- Question closing/duplicate marking
- User profiles and activity

---

## 9. Design LinkedIn

### Problem Statement
Design a professional networking platform with profiles, connections, job postings, and feed. Support messaging and recommendations.

### Why This Question?
- **Frequency**: Common. Tests understanding of social graphs and professional networks.
- **Relevance**: Professional networking is important. Demonstrates connection management and feed algorithms.
- **Interview Value**: Can extend with features like endorsements, groups, premium features.

### Key Design Patterns
- **Observer Pattern**: News feed updates, connection notifications
- **Strategy Pattern**: Feed ranking algorithms
- **Factory Pattern**: Different content types (Post, Job, Article)

### Key Entities
- `User`: LinkedIn user with profile
- `Connection`: User connections (bidirectional)
- `Post`: User posts
- `Job`: Job postings
- `Application`: Job applications
- `Message`: Direct messages
- `Feed`: Personalized news feed

### Approach
1. **User Profiles**: Professional profiles with experience, education
2. **Connections**: Send/accept connection requests
3. **Job Postings**: Create jobs, apply to jobs
4. **News Feed**: Generate personalized feed from connections
5. **Messaging**: Direct messaging between users
6. **Recommendations**: Suggest connections and jobs

### Edge Cases
- Connection request to existing connection
- Self-connection prevention
- Feed for user with no connections
- Job application to own posting
- Message to non-connection (if restricted)

### Common Extensions
- Endorsements and skills
- Groups and communities
- Premium features
- Analytics for job postings
- InMail system

---

## 10. Design Car Rental System

### Problem Statement
Design a car rental system with vehicle management, reservations, and billing. Support different vehicle types and pricing strategies.

### Why This Question?
- **Frequency**: Common. Tests understanding of reservation systems and pricing.
- **Relevance**: Car rental is a common business. Demonstrates inventory management and booking systems.
- **Interview Value**: Can extend with features like insurance, GPS tracking, loyalty programs.

### Key Design Patterns
- **State Pattern**: Vehicle and reservation states
- **Strategy Pattern**: Pricing strategies based on duration and type
- **Factory Pattern**: Different vehicle types

### Key Entities
- `Vehicle`: Rental vehicle
- `VehicleType`: Car, SUV, Truck, etc.
- `Reservation`: Vehicle reservation
- `Customer`: Rental customer
- `Payment`: Payment processing
- `Invoice`: Rental invoice

### Approach
1. **Vehicle Management**: Add vehicles, track availability, maintenance
2. **Reservation System**: Create reservations, check availability
3. **Pricing**: Calculate rental cost based on duration and vehicle type
4. **Check-out**: Assign vehicle, process payment
5. **Check-in**: Return vehicle, calculate additional charges
6. **Billing**: Generate invoices, handle payments

### Edge Cases
- Vehicle unavailable during reservation
- Early return or late return
- Vehicle damage assessment
- Reservation cancellation
- Concurrent reservation attempts

### Common Extensions
- GPS tracking
- Insurance options
- Loyalty program
- Vehicle maintenance scheduling
- Multi-location support

---

## 11. Design an Online Auction System

### Problem Statement
Design an auction system where sellers can list items and buyers can bid. Support automatic bidding (proxy bids) and auction closing.

### Why This Question?
- **Frequency**: Common. Tests understanding of bidding logic and state management.
- **Relevance**: Online auctions are popular. Demonstrates complex business rules and state transitions.
- **Interview Value**: Can extend with features like reserve price, auction extensions, bid history.

### Key Design Patterns
- **Observer Pattern**: Bid notifications, auction closing notifications
- **Strategy Pattern**: Different bidding strategies (manual, proxy, automatic)
- **State Pattern**: Auction states (Active, Closed, Cancelled)

### Key Entities
- `Auction`: Auction listing
- `Item`: Item being auctioned
- `Bid`: Bid on auction
- `User`: Seller or buyer
- `ProxyBid`: Automatic bidding configuration

### Approach
1. **Auction Creation**: Create auction with item, starting price, duration
2. **Bidding**: Place bids, validate bid amount
3. **Proxy Bidding**: Automatic bidding up to maximum
4. **Auction Closing**: Close auction, determine winner
5. **Notifications**: Notify on new bids, auction closing
6. **Payment**: Process payment from winner

### Edge Cases
- Bid lower than current highest
- Bid at exact closing time
- Multiple bids at same amount
- Auction with no bids
- Reserve price not met
- Concurrent bids

### Common Extensions
- Auction extensions (sniping protection)
- Reserve price
- Buy it now option
- Bid increments
- Auction categories

---

## 12. Design a Digital Wallet Service

### Problem Statement
Design a digital wallet for storing money, making payments, and transferring funds. Support transaction history and multiple payment methods.

### Why This Question?
- **Frequency**: Common. Tests understanding of financial transactions and state management.
- **Relevance**: Digital wallets are ubiquitous. Demonstrates transaction processing and balance management.
- **Interview Value**: Can extend with features like rewards, budgeting, bill payments.

### Key Design Patterns
- **Command Pattern**: Transaction operations with undo capability
- **Observer Pattern**: Transaction notifications
- **Strategy Pattern**: Different payment methods

### Key Entities
- `Wallet`: User wallet
- `Transaction`: Financial transaction
- `TransactionType`: Credit, Debit, Transfer
- `PaymentMethod`: Payment method (Card, UPI, Bank)
- `Balance`: Wallet balance

### Approach
1. **Wallet Management**: Create wallet, check balance
2. **Add Money**: Add funds to wallet
3. **Withdraw Money**: Withdraw funds from wallet
4. **Transfer**: Transfer between wallets
5. **Payment**: Make payments using wallet
6. **Transaction History**: Track all transactions

### Edge Cases
- Insufficient balance
- Concurrent transactions
- Transaction failures
- Negative balance prevention
- Duplicate transaction prevention

### Common Extensions
- Rewards and cashback
- Budgeting features
- Bill payments
- Recurring payments
- Transaction limits

---

## 13. Design Airline Management System

### Problem Statement
Design an airline system for flight booking, seat management, and check-in. Support different seat types and pricing.

### Why This Question?
- **Frequency**: Common. Tests understanding of booking systems and seat management.
- **Relevance**: Airline systems are complex. Demonstrates reservation management and state tracking.
- **Interview Value**: Can extend with features like meal selection, baggage, frequent flyer programs.

### Key Design Patterns
- **State Pattern**: Booking and flight states
- **Strategy Pattern**: Pricing strategies based on seat type and timing
- **Factory Pattern**: Different seat types (Economy, Business, First)

### Key Entities
- `Flight`: Airline flight
- `Seat`: Aircraft seat
- `Booking`: Flight booking
- `Passenger`: Flight passenger
- `Ticket`: Flight ticket
- `CheckIn`: Check-in information

### Approach
1. **Flight Management**: Create flights, manage schedules
2. **Seat Management**: Seat layout, availability tracking
3. **Booking**: Book flights, select seats
4. **Check-in**: Check-in process, seat assignment
5. **Baggage**: Baggage management
6. **Pricing**: Calculate ticket prices

### Edge Cases
- Overbooking handling
- Seat already booked
- Flight cancellation
- Check-in deadline
- Baggage weight limits

### Common Extensions
- Meal selection
- Frequent flyer program
- Seat upgrades
- Standby list
- Multi-city bookings

---

## 14. Design a Concert Ticket Booking System

### Problem Statement
Design a system for booking concert tickets with seat selection and payment. Support different ticket tiers and cancellation.

### Why This Question?
- **Frequency**: Common. Tests understanding of seat selection and booking systems.
- **Relevance**: Ticket booking is common. Demonstrates concurrent booking handling and seat management.
- **Interview Value**: Can extend with features like waitlist, VIP tickets, group bookings.

### Key Design Patterns
- **State Pattern**: Seat and booking states
- **Observer Pattern**: Seat availability updates
- **Strategy Pattern**: Pricing strategies for different tiers

### Key Entities
- `Concert`: Concert event
- `Venue`: Concert venue
- `Seat`: Venue seat
- `Ticket`: Concert ticket
- `Booking`: Ticket booking
- `TicketTier`: Different ticket categories

### Approach
1. **Concert Management**: Create concerts, manage venues
2. **Seat Selection**: View available seats, select seats
3. **Booking**: Book tickets, reserve seats temporarily
4. **Payment**: Process payment for tickets
5. **Cancellation**: Cancel bookings, release seats
6. **Ticket Generation**: Generate tickets after payment

### Edge Cases
- Seat already booked
- Concurrent seat selection
- Payment failure after seat reservation
- Cancellation policy
- Sold out concert

### Common Extensions
- Waitlist for sold out shows
- Group bookings
- VIP tickets
- Season passes
- Ticket transfer

---

## 15. Design CricInfo

### Problem Statement
Design a cricket information system with live scores, match details, and player statistics. Support real-time updates and commentary.

### Why This Question?
- **Frequency**: Common for sports-related interviews. Tests understanding of real-time systems.
- **Relevance**: Sports apps are popular. Demonstrates real-time data updates and statistics.
- **Interview Value**: Can extend with features like predictions, fantasy leagues, video highlights.

### Key Design Patterns
- **Observer Pattern**: Live score updates to subscribers
- **Strategy Pattern**: Different scoring algorithms and statistics
- **Factory Pattern**: Different match types (Test, ODI, T20)

### Key Entities
- `Match`: Cricket match
- `Team`: Cricket team
- `Player`: Cricket player
- `Ball`: Individual ball in match
- `Score`: Match score
- `Statistics`: Player and team statistics
- `Commentary`: Match commentary

### Approach
1. **Match Management**: Create matches, manage teams
2. **Live Scoring**: Update scores in real-time
3. **Statistics**: Calculate and display statistics
4. **Commentary**: Add and display commentary
5. **Player Management**: Track player performance
6. **Notifications**: Notify users of score updates

### Edge Cases
- Network failure during live update
- Concurrent score updates
- Invalid score entries
- Match cancellation
- Statistics calculation errors

### Common Extensions
- Fantasy cricket
- Match predictions
- Video highlights
- Player comparisons
- Historical data analysis

---

## 16. Design Splitwise

### Problem Statement
Design an expense sharing app where users can split bills and track who owes whom. Support different split types and debt simplification.

### Why This Question?
- **Frequency**: Common. Tests understanding of graph algorithms and debt optimization.
- **Relevance**: Expense sharing is common. Demonstrates complex calculations and optimization.
- **Interview Value**: Can extend with features like groups, recurring expenses, currency conversion.

### Key Design Patterns
- **Strategy Pattern**: Different split strategies (equal, unequal, percentage)
- **Command Pattern**: Expense operations
- **Observer Pattern**: Balance updates and notifications

### Key Entities
- `User`: App user
- `Expense`: Expense entry
- `Split`: How expense is split
- `Balance`: Who owes whom
- `Group`: Expense group
- `Settlement`: Debt settlement

### Approach
1. **Expense Management**: Add expenses, specify participants
2. **Splitting**: Split expenses (equal, unequal, percentage)
3. **Balance Tracking**: Track who owes whom
4. **Debt Simplification**: Minimize transactions algorithm
5. **Groups**: Manage expense groups
6. **Settlement**: Mark expenses as settled

### Edge Cases
- User not in participants list
- Negative amounts
- Zero amount expenses
- Circular debts
- Single participant expense

### Common Extensions
- Recurring expenses
- Currency conversion
- Expense categories
- Bill scanning
- Expense reports

---

## 17. Design Course Registration System

### Problem Statement
Design a university course registration system with prerequisites and capacity management. Support waitlist and schedule conflict detection.

### Why This Question?
- **Frequency**: Common. Tests understanding of constraint validation and waitlist management.
- **Relevance**: Course registration is common in universities. Demonstrates complex business rules.
- **Interview Value**: Can extend with features like course recommendations, grade prerequisites, priority registration.

### Key Design Patterns
- **State Pattern**: Registration states (Registered, Waitlisted, Dropped)
- **Strategy Pattern**: Registration strategies and priority rules
- **Observer Pattern**: Waitlist notifications

### Key Entities
- `Course`: University course
- `Student`: University student
- `Enrollment`: Course enrollment
- `Prerequisite`: Course prerequisites
- `Waitlist`: Waitlist for full courses
- `Schedule`: Course schedule

### Approach
1. **Course Management**: Create courses, set capacity
2. **Registration**: Register for courses
3. **Prerequisite Checking**: Validate prerequisites
4. **Schedule Conflict**: Detect time conflicts
5. **Waitlist**: Add to waitlist when course full
6. **Auto-enrollment**: Enroll from waitlist on drop

### Edge Cases
- Prerequisites not met
- Schedule conflict
- Course already full
- Already enrolled
- Circular prerequisites
- Waitlist position

### Common Extensions
- Course recommendations
- Grade prerequisites
- Priority registration
- Course search and filtering
- Enrollment history

---

## 18. Design Movie Ticket Booking System

### Problem Statement
Design a system for booking movie tickets with seat selection and show management. Support different show timings and cancellation.

### Why This Question?
- **Frequency**: Common. Tests understanding of booking systems and concurrent seat selection.
- **Relevance**: Movie booking is ubiquitous. Demonstrates reservation management.
- **Interview Value**: Can extend with features like food ordering, loyalty programs, premium seats.

### Key Design Patterns
- **State Pattern**: Seat and booking states
- **Observer Pattern**: Seat availability updates
- **Strategy Pattern**: Pricing strategies

### Key Entities
- `Movie`: Movie information
- `Show`: Movie show
- `Theater`: Movie theater
- `Seat`: Theater seat
- `Booking`: Ticket booking
- `Ticket`: Movie ticket

### Approach
1. **Show Management**: Create shows, manage timings
2. **Seat Selection**: View and select available seats
3. **Booking**: Book tickets, reserve seats
4. **Payment**: Process payment
5. **Cancellation**: Cancel bookings, refund
6. **Ticket Generation**: Generate tickets

### Edge Cases
- Seat already booked
- Concurrent seat selection
- Show cancellation
- Payment failure
- Refund processing

### Common Extensions
- Food and beverage ordering
- Loyalty program
- Premium seats
- Group bookings
- Movie recommendations

---

## 19. Design Online Stock Brokerage System

### Problem Statement
Design a stock trading platform with order management and portfolio tracking. Support different order types and real-time prices.

### Why This Question?
- **Frequency**: Common for fintech interviews. Tests understanding of trading systems.
- **Relevance**: Stock trading platforms are complex. Demonstrates order management and real-time data.
- **Interview Value**: Can extend with features like options trading, margin trading, alerts.

### Key Design Patterns
- **Observer Pattern**: Price updates and market data
- **Strategy Pattern**: Different order types (Market, Limit, Stop)
- **Command Pattern**: Trade operations

### Key Entities
- `Stock`: Stock symbol
- `Order`: Trading order
- `OrderType`: Market, Limit, Stop orders
- `Portfolio`: User portfolio
- `Transaction`: Trade transaction
- `Price`: Real-time stock price

### Approach
1. **Order Management**: Create orders, validate orders
2. **Order Execution**: Execute orders, match buy/sell
3. **Portfolio Tracking**: Track holdings and P&L
4. **Price Updates**: Real-time price updates
5. **Transaction History**: Track all transactions
6. **Risk Management**: Validate orders against limits

### Edge Cases
- Insufficient funds
- Stock not available
- Order cancellation
- Market hours validation
- Price changes during order
- Partial order execution

### Common Extensions
- Options trading
- Margin trading
- Price alerts
- Watchlists
- Advanced charting

---

## 20. Design Music Streaming Service like Spotify

### Problem Statement
Design a music streaming platform with playlists, recommendations, and streaming. Support different content types and user preferences.

### Why This Question?
- **Frequency**: Common. Tests understanding of media streaming and recommendation systems.
- **Relevance**: Music streaming is popular. Demonstrates content management and personalization.
- **Interview Value**: Can extend with features like social sharing, podcasts, offline playback.

### Key Design Patterns
- **Strategy Pattern**: Recommendation algorithms
- **Observer Pattern**: Playlist updates and sharing
- **Factory Pattern**: Different content types (Song, Podcast, Album)

### Key Entities
- `Song`: Music track
- `Album`: Music album
- `Playlist`: User playlist
- `User`: Streaming user
- `Recommendation`: Music recommendations
- `Stream`: Music streaming session

### Approach
1. **Music Library**: Manage songs, albums, artists
2. **Playlist Management**: Create, share, collaborate on playlists
3. **Streaming**: Stream music, handle buffering
4. **Recommendations**: Generate personalized recommendations
5. **User Preferences**: Track listening history and preferences
6. **Search**: Search songs, artists, playlists

### Edge Cases
- Song not available in region
- Playlist with deleted songs
- Concurrent playlist modifications
- Streaming interruptions
- Recommendation for new user

### Common Extensions
- Social features (follow, share)
- Podcasts
- Offline playback
- Radio stations
- Lyrics display

---

## 21. Design Online Food Delivery Service like Swiggy

### Problem Statement
Design a food delivery platform connecting restaurants, customers, and delivery partners. Support order tracking and payment processing.

### Why This Question?
- **Frequency**: Common. Tests understanding of multi-actor systems and order management.
- **Relevance**: Food delivery is popular. Demonstrates complex coordination between multiple parties.
- **Interview Value**: Can extend with features like live tracking, ratings, subscription plans.

### Key Design Patterns
- **State Pattern**: Order states (Placed, Confirmed, Preparing, Out for Delivery, Delivered)
- **Observer Pattern**: Order status updates
- **Strategy Pattern**: Delivery partner assignment algorithms

### Key Entities
- `Restaurant`: Food restaurant
- `Menu`: Restaurant menu
- `Order`: Food order
- `Customer`: Ordering customer
- `DeliveryPartner`: Delivery person
- `Payment`: Payment processing

### Approach
1. **Restaurant Management**: Manage restaurants and menus
2. **Order Placement**: Create orders, select items
3. **Order Processing**: Restaurant accepts, prepares order
4. **Delivery Assignment**: Assign delivery partner
5. **Order Tracking**: Track order status in real-time
6. **Payment**: Process payment, handle refunds

### Edge Cases
- Restaurant unavailable
- Item out of stock
- Delivery partner not available
- Order cancellation
- Payment failure
- Delivery failure

### Common Extensions
- Live order tracking
- Ratings and reviews
- Subscription plans
- Scheduled orders
- Group ordering

---

## 📝 Practice Strategy

1. **Identify Core Entities**: Start with main business objects
2. **Define Relationships**: Model associations, aggregations, compositions
3. **State Management**: Identify entities with states and transitions
4. **Business Rules**: Implement validation and business logic
5. **Scalability Considerations**: Think about performance and optimization
6. **Extensibility**: Design for future features

---

## 🔗 Related Resources

- [Classical Problems](../Classical-Problems/Questions.md)
- [Design Patterns Overview](../Design-Patterns-Overview.md)
- [HLD Questions](../../02-HLD-Questions/)

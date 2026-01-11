# Feature-Rich Machine Coding Questions

These problems require implementing multiple features with proper design. Typically 90-120 minutes.

## 1. Design a Ride-Sharing Service (like Uber)

### Problem Statement
Implement a ride-sharing service where riders can book rides, drivers can accept rides, track ride status, and calculate fare. Support features like ride history, rating system, and payment.

### Time: 120 minutes

### Core Features (Must Have)
- User registration (Rider, Driver)
- Request ride (source, destination)
- Accept ride (driver)
- Track ride status
- Calculate fare (distance-based)
- Complete ride
- Rate ride

### Nice-to-Have Features
- Ride history
- Payment processing
- Driver availability
- Ride cancellation
- Surge pricing
- Multiple vehicle types

### Approach
1. **Design Models (15 min)**: User, Ride, Driver, Location, Payment
2. **User Management (15 min)**: Registration, authentication
3. **Ride Request (20 min)**: Create request, find nearby drivers
4. **Ride Management (25 min)**: Accept, start, complete, cancel
5. **Fare Calculation (15 min)**: Distance-based pricing
6. **Rating System (15 min)**: Rate ride, update driver rating
7. **Ride History (10 min)**: Store and retrieve past rides
8. **Testing (5 min)**: Test scenarios

### Key Classes
```java
class User {
    String userId;
    String name;
    UserType type; // RIDER, DRIVER
    Location location;
    double rating;
}

class Ride {
    String rideId;
    User rider;
    User driver;
    Location source;
    Location destination;
    RideStatus status;
    double fare;
    double distance;
    Date startTime;
    Date endTime;
}

class RideService {
    Ride requestRide(String riderId, Location source, Location dest);
    void acceptRide(String driverId, String rideId);
    void startRide(String rideId);
    void completeRide(String rideId);
    double calculateFare(double distance, VehicleType type);
}
```

### Edge Cases
- No drivers available
- Driver rejects ride
- Ride cancellation
- Invalid locations
- Concurrent ride requests
- Payment failure

---

## 2. Design an Online Auction System

### Problem Statement
Implement an online auction system where sellers can create auctions, buyers can place bids, and the system determines winners. Support features like bid history, automatic bidding, and auction closing.

### Time: 120 minutes

### Core Features (Must Have)
- Create auction (item, starting price, duration)
- Place bid
- Get current highest bid
- Auto-close auction when time expires
- Determine winner
- Bid history

### Nice-to-Have Features
- Automatic bidding (proxy bidding)
- Reserve price
- Bid increment rules
- Auction extensions (sniping protection)
- Notifications

### Approach
1. **Design Models (15 min)**: Auction, Bid, User, Item
2. **Auction Creation (15 min)**: Create auction with details
3. **Bidding System (30 min)**: Place bid, validate, update highest bid
4. **Auction Closing (20 min)**: Timer, auto-close, determine winner
5. **Bid History (15 min)**: Store and retrieve bids
6. **Automatic Bidding (15 min)**: Proxy bidding logic
7. **Testing (10 min)**: Test bidding scenarios

### Key Classes
```java
class Auction {
    String auctionId;
    Item item;
    User seller;
    double startingPrice;
    double reservePrice;
    double currentHighestBid;
    User currentHighestBidder;
    Date startTime;
    Date endTime;
    AuctionStatus status;
    List<Bid> bidHistory;
}

class Bid {
    String bidId;
    String auctionId;
    User bidder;
    double amount;
    Date timestamp;
    boolean isProxyBid;
}

class AuctionService {
    Auction createAuction(String sellerId, Item item, double startPrice, int duration);
    void placeBid(String auctionId, String bidderId, double amount);
    void closeAuction(String auctionId);
    User determineWinner(String auctionId);
}
```

### Edge Cases
- Bid lower than current highest
- Bid at exact closing time
- Multiple bids at same amount
- Auction with no bids
- Reserve price not met
- Concurrent bids

---

## 3. Design a Restaurant Management System

### Problem Statement
Implement a restaurant management system with features like table booking, menu management, order placement, kitchen queue, and billing. Support multiple restaurants and staff roles.

### Time: 120 minutes

### Core Features (Must Have)
- Restaurant and table management
- Menu management (items, categories, pricing)
- Table booking
- Order placement
- Kitchen queue (order status)
- Billing and payment
- Staff management (Waiter, Chef, Manager)

### Nice-to-Have Features
- Order modifications
- Split billing
- Inventory management
- Customer feedback
- Reports and analytics

### Approach
1. **Design Models (20 min)**: Restaurant, Table, Menu, Order, Staff
2. **Restaurant Setup (15 min)**: Create restaurant, tables, menu
3. **Booking System (15 min)**: Book table, check availability
4. **Order Management (25 min)**: Place order, update status, kitchen queue
5. **Billing (15 min)**: Calculate bill, process payment
6. **Staff Management (15 min)**: Assign staff, track responsibilities
7. **Testing (15 min)**: Test workflows

### Key Classes
```java
class Restaurant {
    String restaurantId;
    String name;
    List<Table> tables;
    Menu menu;
    List<Staff> staff;
}

class Table {
    String tableId;
    int capacity;
    TableStatus status; // AVAILABLE, OCCUPIED, RESERVED
    Booking currentBooking;
}

class Order {
    String orderId;
    Table table;
    List<OrderItem> items;
    OrderStatus status; // PLACED, PREPARING, READY, SERVED
    Staff waiter;
    double totalAmount;
}

class OrderService {
    void placeOrder(String tableId, List<OrderItem> items);
    void updateOrderStatus(String orderId, OrderStatus status);
    Bill generateBill(String orderId);
}
```

### Edge Cases
- Table already booked
- Order modification after kitchen starts
- Kitchen queue full
- Payment failure
- Staff assignment conflicts
- Menu item unavailable

---

## 4. Design a Social Media Feed System

### Problem Statement
Implement a social media feed system where users can create posts, follow others, and see a personalized feed. Support features like likes, comments, and trending posts.

### Time: 120 minutes

### Core Features (Must Have)
- User registration and profiles
- Create post (text, optional media)
- Follow/unfollow users
- View personalized feed (posts from followed users)
- Like and unlike posts
- Comment on posts
- View user profile and posts

### Nice-to-Have Features
- Trending posts
- Post search
- Hashtags
- Post sharing
- Notifications

### Approach
1. **Design Models (20 min)**: User, Post, Comment, Like, Follow
2. **User Management (15 min)**: Registration, profiles
3. **Post Creation (15 min)**: Create post, store media references
4. **Follow System (15 min)**: Follow/unfollow, maintain graph
5. **Feed Generation (25 min)**: Generate feed from followed users
6. **Interactions (20 min)**: Like, comment functionality
7. **Testing (10 min)**: Test feed and interactions

### Key Classes
```java
class User {
    String userId;
    String username;
    String name;
    Set<String> following; // user IDs
    Set<String> followers; // user IDs
}

class Post {
    String postId;
    String userId;
    String content;
    Date createdAt;
    int likeCount;
    int commentCount;
    List<String> mediaUrls;
}

class Feed {
    String userId;
    List<Post> posts; // sorted by time
    Date lastUpdated;
}

class SocialMediaService {
    void createPost(String userId, String content);
    void followUser(String followerId, String followeeId);
    Feed getFeed(String userId);
    void likePost(String userId, String postId);
    void commentOnPost(String userId, String postId, String comment);
}
```

### Edge Cases
- User follows themselves
- Duplicate likes
- Feed for user with no follows
- Large number of follows (performance)
- Concurrent likes/comments
- Deleted posts in feed

---

## 5. Design a Course Registration System

### Problem Statement
Implement a course registration system for a university where students can register for courses, waitlist when full, and administrators can manage courses and enrollments.

### Time: 120 minutes

### Core Features (Must Have)
- Course management (create, update, capacity)
- Student registration for courses
- Waitlist when course is full
- Automatic enrollment from waitlist
- Prerequisite checking
- Course schedule and conflicts
- Drop course

### Nice-to-Have Features
- Course search and filtering
- Enrollment history
- Grade management
- Course recommendations
- Notifications for waitlist

### Approach
1. **Design Models (20 min)**: Course, Student, Enrollment, Waitlist, Prerequisite
2. **Course Management (15 min)**: Create, update courses, set capacity
3. **Registration (25 min)**: Register, check prerequisites, handle conflicts
4. **Waitlist System (20 min)**: Add to waitlist, auto-enroll on drop
5. **Drop Course (15 min)**: Drop enrollment, process waitlist
6. **Schedule Management (15 min)**: Check time conflicts
7. **Testing (10 min)**: Test registration scenarios

### Key Classes
```java
class Course {
    String courseId;
    String name;
    int capacity;
    int enrolledCount;
    Schedule schedule;
    List<String> prerequisites; // course IDs
}

class Enrollment {
    String enrollmentId;
    String studentId;
    String courseId;
    EnrollmentStatus status; // ENROLLED, WAITLISTED
    Date enrolledAt;
}

class RegistrationService {
    Enrollment registerCourse(String studentId, String courseId);
    void dropCourse(String studentId, String courseId);
    boolean checkPrerequisites(String studentId, String courseId);
    boolean checkScheduleConflict(String studentId, String courseId);
    void processWaitlist(String courseId);
}
```

### Edge Cases
- Course already full
- Prerequisites not met
- Schedule conflict
- Already enrolled
- Waitlist position
- Concurrent registration

---

## 6. Design Online Tic-Tac-Toe Game

### Problem Statement
Implement an online tic-tac-toe game that supports multiple concurrent gaming sessions. Handle player matching, game state management, and real-time updates. Consider scalability for multiple simultaneous games.

### Time: 120 minutes

### Core Features (Must Have)
- Player registration and matching
- Create game session
- Make moves (validate and update)
- Check win/draw conditions
- Handle player disconnection
- Game state persistence

### Nice-to-Have Features
- Spectator mode
- Game history
- Leaderboard
- Rematch functionality
- Chat between players

### Approach
1. **Design Models (20 min)**: Player, Game, Move, GameSession
2. **Player Management (15 min)**: Registration, matching, queue
3. **Game Session (25 min)**: Create session, manage state
4. **Move Validation (20 min)**: Validate moves, update board
5. **Win Detection (15 min)**: Check win/draw conditions
6. **State Management (15 min)**: Persist state, handle disconnects
7. **Testing (10 min)**: Test concurrent games, edge cases

### Key Classes
```java
class Player {
    String playerId;
    String username;
    GameStatus status; // WAITING, PLAYING, OFFLINE
}

class Game {
    String gameId;
    Player player1;
    Player player2;
    char[][] board;
    GameStatus status; // WAITING, IN_PROGRESS, FINISHED
    Player currentPlayer;
    
    boolean makeMove(int row, int col, String playerId);
    boolean isWinner(char player);
    boolean isDraw();
}

class GameManager {
    Queue<Player> waitingPlayers;
    Map<String, Game> activeGames;
    
    Game matchPlayers();
    void handlePlayerDisconnect(String playerId);
}
```

### Edge Cases
- Player disconnects mid-game
- Concurrent moves (prevent with locks)
- Invalid move attempts
- Game timeout (player doesn't move)
- Multiple games per player (if allowed)

### Scalability Considerations
- Use message queue for game events
- Distribute games across servers
- Cache active game states
- Use WebSockets for real-time updates

---

## 📝 Practice Strategy

1. **Plan First**: Spend 10-15 minutes designing structure
2. **Prioritize Features**: Implement must-have features first
3. **Incremental Development**: Get basic flow working, then add features
4. **Handle Edge Cases**: Add validation as you implement
5. **Test Workflows**: Test complete user journeys
6. **Code Quality**: Maintain clean code even with time pressure

---

## 🔗 Related Resources

- [Time-Limited Problems](../Time-Limited/Questions.md)
- [LLD Questions](../../01-LLD-Questions/)
- [Code Structure Best Practices](../../05-Resources/Code-Structure.md)

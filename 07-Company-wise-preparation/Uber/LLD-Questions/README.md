# Uber - Low-Level Design Questions

Uber-specific LLD questions focused on ride-sharing and real-time systems.

## Common LLD Questions at Uber

### 1. Design Uber Ride Booking System

**Problem Statement**: Design a ride booking system where riders can request rides, drivers can accept, and the system tracks ride status in real-time.

**Why This Question?**
- **Core Uber Product**: Ride booking is fundamental
- **Real-Time**: Real-time matching and tracking
- **State Management**: Complex ride lifecycle

**Key Design Patterns**:
- **State Pattern**: Ride states (Requested, Accepted, InProgress, Completed)
- **Observer Pattern**: Real-time location updates
- **Strategy Pattern**: Driver matching algorithms

**Key Entities**:
- `Ride`: Ride request and details
- `Rider`: Customer requesting ride
- `Driver`: Driver providing ride
- `Location`: Geographic location
- `Pricing`: Dynamic pricing calculation

**Approach**:
1. Model ride, rider, driver entities
2. Ride request and matching
3. Real-time location tracking
4. Ride state management
5. Pricing calculation

**Edge Cases**:
- No drivers available
- Driver cancellation
- Rider cancellation
- Concurrent ride requests
- Location updates during ride

---

### 2. Design Uber Surge Pricing System

**Problem Statement**: Design a dynamic pricing system that adjusts ride prices based on demand, supply, and other factors.

**Why This Question?**
- **Uber Feature**: Surge pricing is key feature
- **Algorithm**: Complex pricing algorithms
- **Real-Time**: Real-time price updates

**Key Design Patterns**:
- **Strategy Pattern**: Different pricing strategies
- **Observer Pattern**: Demand/supply updates
- **Factory Pattern**: Creating pricing rules

**Key Entities**:
- `PricingRule`: Pricing rule configuration
- `Demand`: Current demand metrics
- `Supply`: Available drivers
- `SurgeMultiplier`: Price multiplier
- `Location`: Geographic area

**Approach**:
1. Calculate demand metrics
2. Calculate supply metrics
3. Determine surge multiplier
4. Apply pricing rules
5. Update prices in real-time

**Edge Cases**:
- Sudden demand spikes
- Low supply scenarios
- Price cap limits
- Concurrent price updates
- Geographic boundaries

---

### 3. Design Uber Driver Allocation System

**Problem Statement**: Design a system that matches riders with nearby drivers efficiently, considering distance, driver availability, and preferences.

**Why This Question?**
- **Core Algorithm**: Driver matching is critical
- **Optimization**: Minimize wait time
- **Real-Time**: Real-time matching

**Key Design Patterns**:
- **Strategy Pattern**: Different matching algorithms
- **Observer Pattern**: Driver location updates
- **Factory Pattern**: Creating match strategies

**Key Entities**:
- `Driver`: Available driver
- `RideRequest`: Rider's request
- `Match`: Driver-rider match
- `Location`: Geographic coordinates
- `MatchingAlgorithm`: Matching logic

**Approach**:
1. Track driver locations
2. Find nearby drivers
3. Rank drivers by distance, rating
4. Assign best match
5. Handle match conflicts

**Edge Cases**:
- Multiple requests for same driver
- Driver offline during matching
- No nearby drivers
- Driver rejection
- Concurrent matching

---

## 📝 Uber Interview Tips

1. **Real-Time Systems**: WebSockets, real-time updates
2. **Location Services**: Geospatial data, distance calculations
3. **Matching Algorithms**: Optimization problems
4. **State Management**: Complex state machines
5. **Scale**: Millions of rides, real-time tracking

---

## 🔗 Related Resources

- [Uber HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Ride-Sharing Systems](../../../03-Machine-Coding/Feature-Rich/Questions.md#1-design-a-ride-sharing-service-like-uber)

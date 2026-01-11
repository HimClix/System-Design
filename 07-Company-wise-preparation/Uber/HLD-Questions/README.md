# Uber - High-Level Design Questions

Uber-specific HLD questions focused on ride-sharing at massive scale.

## Common HLD Questions at Uber

### 1. Design Uber (Ride-Sharing Platform)

**Problem Statement**: Design a ride-sharing platform that connects riders with drivers, handles real-time location tracking, dynamic pricing, and processes millions of rides daily.

**Why This Question?**
- **Core Business**: Ride-sharing is Uber's main business
- **Real-Time**: Real-time matching and tracking
- **Scale**: Millions of rides, billions of location updates

**Requirements**:
- Rider and driver registration
- Real-time ride matching
- Location tracking
- Dynamic pricing (surge)
- Payment processing
- Handle millions of users

**Scale Estimation**:
- **Users**: 100M+ monthly active users
- **Rides**: Millions per day
- **Location Updates**: Billions per day
- **QPS**: 100K+ requests/second
- **Storage**: Petabytes of data

**High-Level Design**:
```
Riders/Drivers → API Gateway → Services → Databases
                        ↓
                  Matching Service
                        ↓
                  Location Service
                        ↓
                  Pricing Service
                        ↓
                  Payment Service
```

**Key Components**:
1. **Matching Service**: Match riders with drivers
2. **Location Service**: Real-time location tracking
3. **Pricing Service**: Dynamic pricing
4. **Payment Service**: Payment processing
5. **Notification Service**: Real-time notifications
6. **Analytics Service**: Ride analytics

**Detailed Design**:
- **Matching**: Geospatial indexing, real-time matching
- **Location**: WebSockets, location updates
- **Pricing**: Demand/supply algorithms, surge pricing
- **Payments**: Payment gateway, transaction processing
- **Notifications**: Push notifications, SMS
- **Storage**: Time-series data, ride history

**Trade-offs**:
- **Matching Latency**: Faster matching vs better matches
- **Location Accuracy**: More updates vs battery/bandwidth
- **Pricing**: Higher revenue vs user experience

---

### 2. Design Uber Eats (Food Delivery)

**Problem Statement**: Design a food delivery platform that connects customers, restaurants, and delivery partners with real-time order tracking.

**Why This Question?**
- **Uber Product**: Uber Eats is major product
- **Logistics**: Similar to ride-sharing but different
- **Scale**: Millions of orders

**Requirements**:
- Restaurant and menu management
- Order placement and tracking
- Delivery partner assignment
- Real-time tracking
- Payment processing

**Scale Estimation**:
- **Users**: 100M+ users
- **Orders**: Millions per day
- **Restaurants**: Millions of restaurants
- **QPS**: 50K+ requests/second

**High-Level Design**:
```
Customers → Order Service → Restaurant → Delivery Service
                ↓
          Menu Service
                ↓
          Tracking Service
                ↓
          Payment Service
```

**Key Components**:
1. **Order Service**: Order management
2. **Menu Service**: Restaurant menus
3. **Delivery Service**: Delivery partner assignment
4. **Tracking Service**: Real-time order tracking
5. **Payment Service**: Payment processing

**Detailed Design**:
- **Orders**: State machine, event-driven
- **Menus**: Cached menus, real-time updates
- **Delivery**: Matching algorithm, assignment
- **Tracking**: Real-time location updates
- **Payments**: Split payments (restaurant, delivery, platform)

**Trade-offs**:
- **Delivery Time**: Faster delivery vs cost
- **Matching**: Better matches vs latency
- **Tracking**: More updates vs battery

---

### 3. Surge Pricing System: Uber - Stream Processing

**Problem Statement**: Design a surge pricing system that adjusts ride prices based on real-time demand and supply using stream processing.

**Why This Question?**
- **Uber Question**: Core Uber feature
- **Very Hard**: Complex stream processing
- **Real-Time**: Real-time price updates critical

**Requirements**:
- Calculate surge multiplier in real-time
- Stream processing for demand/supply data
- Price updates every few seconds
- Handle millions of location updates

**Scale Estimation**:
- **Location Updates**: Millions per second
- **Price Updates**: Thousands per second
- **Regions**: Thousands of regions
- **Latency**: < 1 second

**High-Level Design**:
```
Location Updates → Kafka → Stream Processing → Surge Calculator → Price Service
                        ↓
                  Demand/Supply Aggregator
                        ↓
                  Surge Multiplier
```

**Key Components**:
1. **Stream Processing**: Kafka, Flink
2. **Demand Aggregator**: Aggregate ride requests
3. **Supply Aggregator**: Aggregate available drivers
4. **Surge Calculator**: Calculate surge multiplier
5. **Price Service**: Update prices in real-time

**Detailed Design**:
- **Streaming**: Kafka for event streaming
- **Processing**: Flink/Spark for stream processing
- **Aggregation**: Time-windowed aggregation
- **Surge**: Algorithm based on demand/supply ratio
- **Updates**: Real-time price updates via WebSockets

**Trade-offs**:
- **Latency vs Accuracy**: Faster updates vs better calculations
- **Granularity**: More granular vs processing cost
- **Storage**: More historical data vs cost

---

### 4. Design an ETA Service and Location Sharing Between Driver and Rider

**Problem Statement**: Design a system that calculates ETAs and shares real-time locations between drivers and riders.

**Why This Question?**
- **Uber Question**: Core functionality
- **Very Hard**: Complex geospatial calculations
- **Real-Time**: Real-time location sharing

**Requirements**:
- Calculate ETAs accurately
- Real-time location sharing
- Handle millions of concurrent users
- Low latency (< 1 second)

**Scale Estimation**:
- **Location Updates**: Millions per second
- **ETA Calculations**: Millions per second
- **Concurrent Users**: Millions
- **Latency**: < 1 second

**High-Level Design**:
```
Drivers/Riders → Location Service → ETA Calculator → WebSocket Service
                        ↓
                  Route Service (Google Maps API)
                        ↓
                  Traffic Service
```

**Key Components**:
1. **Location Service**: Track locations
2. **Route Service**: Calculate routes
3. **ETA Calculator**: Calculate ETAs
4. **Traffic Service**: Real-time traffic data
5. **WebSocket Service**: Real-time updates

**Detailed Design**:
- **Location**: Real-time GPS tracking
- **Routing**: Google Maps API, route optimization
- **ETA**: Traffic-aware ETA calculation
- **Sharing**: WebSocket for location sharing
- **Caching**: Cache routes and ETAs

**Trade-offs**:
- **Accuracy vs Cost**: More accurate vs API costs
- **Update Frequency**: More updates vs battery/bandwidth
- **Latency**: Lower latency vs better accuracy

---

### 5. Design a Distributed Tracing System

**Problem Statement**: Design a distributed tracing system that tracks requests across multiple microservices.

**Why This Question?**
- **Uber Question**: Critical for microservices
- **Very Hard**: Complex distributed system
- **Observability**: Essential for debugging

**Requirements**:
- Trace requests across services
- Collect and store traces
- Query and visualize traces
- Handle millions of traces

**Scale Estimation**:
- **Traces**: Millions per day
- **Spans**: Billions per day
- **Services**: Hundreds of services
- **Storage**: Petabytes

**High-Level Design**:
```
Services → Tracing Library → Kafka → Trace Processor → Storage → Query Service
```

**Key Components**:
1. **Tracing Library**: Instrument services
2. **Collector**: Collect trace data
3. **Processor**: Process and enrich traces
4. **Storage**: Time-series storage
5. **Query Service**: Query and visualization

**Detailed Design**:
- **Tracing**: OpenTelemetry, trace IDs
- **Collection**: Kafka, message queue
- **Processing**: Enrichment, sampling
- **Storage**: Time-series DB, compression
- **Query**: Fast queries, trace visualization

**Trade-offs**:
- **Sampling**: More traces vs storage cost
- **Retention**: Longer retention vs cost
- **Detail**: More detail vs performance

---

## 📝 Uber Interview Tips

1. **Real-Time Systems**: WebSockets, real-time updates
2. **Geospatial**: Location services, distance calculations
3. **Matching Algorithms**: Optimization, graph algorithms
4. **State Machines**: Complex state transitions
5. **Scale**: Millions of concurrent users
6. **Stream Processing**: Kafka, Flink for real-time processing

---

## 🔗 Related Resources

- [Uber LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Ride-Sharing Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md)
- [
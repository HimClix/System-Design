# Airbnb - High-Level Design Questions

Airbnb-specific HLD questions focused on travel and hospitality platform.

## Common HLD Questions at Airbnb

### 1. Design Airbnb (Travel & Hospitality Platform)

**Problem Statement**: Design a platform that connects hosts and guests, handles property listings, bookings, and payments.

**Why This Question?**
- **Core Business**: Travel platform is Airbnb's business
- **Scale**: Millions of listings, bookings
- **Complexity**: Search, booking, payments

**Requirements**:
- Property listings and search
- Booking management
- Payment processing
- Host and guest management
- Handle millions of users

**Scale Estimation**:
- **Listings**: 7M+ listings
- **Users**: 150M+ users
- **Bookings**: Millions per day
- **QPS**: 50K+ requests/second
- **Storage**: Petabytes of data

**High-Level Design**:
```
Hosts/Guests → API Gateway → Services → Databases
                        ↓
                  Listing Service
                        ↓
                  Search Service
                        ↓
                  Booking Service
                        ↓
                  Payment Service
```

**Key Components**:
1. **Listing Service**: Property listings
2. **Search Service**: Property search and filtering
3. **Booking Service**: Reservation management
4. **Payment Service**: Payment processing
5. **Review Service**: Reviews and ratings

**Detailed Design**:
- **Listings**: Property catalog, photos
- **Search**: Location-based search, filters
- **Bookings**: Availability calendar, pricing
- **Payments**: Split payments (host, platform, taxes)
- **Reviews**: Review system, ratings

**Trade-offs**:
- **Search**: Faster search vs accuracy
- **Bookings**: Real-time availability vs performance
- **Payments**: Security vs speed

---

## 📝 Airbnb Interview Tips

1. **Travel/Hospitality**: Understanding of travel domain
2. **Search**: Location-based search, geospatial
3. **Booking**: Availability, pricing, calendar
4. **Payments**: Split payments, escrow
5. **Scale**: Millions of listings, bookings

---

## 🔗 Related Resources

- [Airbnb LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Booking Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#8-design-hotel-room-booking-system)

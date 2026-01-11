# Netflix - Low-Level Design Questions

Netflix-specific LLD questions focused on streaming and recommendations.

## Common LLD Questions at Netflix

### 1. Design Netflix Content Recommendation System

**Problem Statement**: Design a recommendation system that suggests movies and TV shows to users based on their viewing history and preferences.

**Why This Question?**
- **Core Feature**: Recommendations drive engagement
- **ML/AI**: Machine learning algorithms
- **Personalization**: User-specific recommendations

**Key Design Patterns**:
- **Strategy Pattern**: Different recommendation algorithms
- **Observer Pattern**: User behavior tracking
- **Factory Pattern**: Creating recommendation types

**Key Entities**:
- `User`: Netflix user
- `Content`: Movie/TV show
- `Rating`: User ratings
- `ViewingHistory`: User watch history
- `Recommendation`: Generated recommendations

**Approach**:
1. Track user viewing history
2. Collect user ratings and preferences
3. Implement recommendation algorithms (collaborative filtering, content-based)
4. Generate personalized recommendations
5. Rank and filter recommendations

**Edge Cases**:
- New user (cold start problem)
- Limited viewing history
- Content not rated
- Diverse content preferences

---

### 2. Design Netflix User Profile Management

**Problem Statement**: Design a system to manage user profiles, viewing history, watchlists, and preferences across multiple devices.

**Why This Question?**
- **Core Feature**: Profiles are essential
- **Multi-Device**: Sync across devices
- **State Management**: Profile states

**Key Design Patterns**:
- **State Pattern**: Profile states
- **Observer Pattern**: Profile updates
- **Strategy Pattern**: Different profile types

**Key Entities**:
- `User`: Netflix account
- `Profile`: User profile
- `Watchlist`: Saved content
- `ViewingHistory`: Watch history
- `Preference`: User preferences

**Approach**:
1. Model user and profiles
2. Manage viewing history
3. Handle watchlists
4. Sync across devices
5. Preference management

**Edge Cases**:
- Concurrent profile updates
- Device synchronization
- Profile deletion
- Multiple profiles per account

---

## 📝 Netflix Interview Tips

1. **Streaming**: Video delivery, CDN
2. **Recommendations**: ML algorithms
3. **Scale**: Millions of concurrent streams
4. **Content**: Media processing, storage
5. **Personalization**: User-specific experiences

---

## 🔗 Related Resources

- [Netflix HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Music Streaming](../../../01-LLD-Questions/Real-World-Systems/Questions.md)

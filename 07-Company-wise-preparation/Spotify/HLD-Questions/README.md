# Spotify - High-Level Design Questions

Spotify-specific HLD questions focused on music streaming at scale.

## Common HLD Questions at Spotify

### 1. Design Spotify (Music Streaming Service)

**Problem Statement**: Design a music streaming platform that delivers audio content globally to millions of users with recommendations and offline playback.

**Why This Question?**
- **Core Business**: Music streaming is Spotify's business
- **Scale**: 500M+ users, 100M+ songs
- **Complexity**: Streaming, recommendations, offline

**Requirements**:
- Music library management
- Audio streaming
- Recommendations
- Offline playback
- Multiple device support
- Handle 500M+ users

**Scale Estimation**:
- **Users**: 500M+ monthly active users
- **Songs**: 100M+ songs
- **Streams**: Billions per day
- **Storage**: Petabytes of audio
- **Bandwidth**: Petabytes/day

**High-Level Design**:
```
Users → API Gateway → Services → Databases
              ↓
        Music Service
              ↓
        Streaming Service
              ↓
        Recommendation Engine
              ↓
        CDN
```

**Key Components**:
1. **Music Service**: Song library, metadata
2. **Streaming Service**: Audio streaming
3. **Recommendation Service**: ML-based recommendations
4. **CDN**: Global content delivery
5. **Offline Service**: Offline playback

**Detailed Design**:
- **Library**: Song metadata, indexing
- **Streaming**: Adaptive bitrate, buffering
- **Recommendations**: Collaborative filtering, ML
- **CDN**: Edge caching for popular songs
- **Offline**: Download and sync

**Trade-offs**:
- **Quality vs Bandwidth**: Higher quality vs more bandwidth
- **Recommendations**: Accuracy vs latency
- **Offline**: More storage vs user experience

---

## 📝 Spotify Interview Tips

1. **Music Streaming**: Audio delivery, streaming protocols
2. **Recommendations**: ML algorithms, personalization
3. **Scale**: Millions of users, billions of streams
4. **Real-Time**: Real-time playback, sync
5. **Offline**: Download and sync capabilities

---

## 🔗 Related Resources

- [Spotify LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Music Streaming Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#21-design-music-streaming-service-like-spotify)

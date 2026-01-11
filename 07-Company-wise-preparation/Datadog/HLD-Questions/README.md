# Datadog - High-Level Design Questions

Datadog-specific HLD questions focused on observability platform at scale.

## Common HLD Questions at Datadog

### 1. Design Datadog (Observability Platform)

**Problem Statement**: Design an observability platform that collects metrics, logs, and traces from millions of applications and provides real-time monitoring and alerting.

**Why This Question?**
- **Core Business**: Observability is Datadog's business
- **Scale**: Millions of metrics, logs per second
- **Real-Time**: Real-time monitoring and alerting

**Requirements**:
- Collect metrics, logs, traces
- Store time-series data
- Real-time querying
- Alerting and notifications
- Handle millions of data points/second

**Scale Estimation**:
- **Metrics**: Millions per second
- **Logs**: Billions per day
- **Traces**: Millions per day
- **Customers**: 100K+ customers
- **Storage**: Petabytes of data

**High-Level Design**:
```
Applications → Agents → Ingestion → Storage → Query Service
                            ↓
                      Time-Series DB
                            ↓
                      Alerting Service
                            ↓
                      Dashboard Service
```

**Key Components**:
1. **Agents**: Data collection agents
2. **Ingestion Service**: Data ingestion
3. **Time-Series DB**: Metrics storage
4. **Log Storage**: Log storage and indexing
5. **Query Service**: Data querying
6. **Alerting Service**: Alert generation

**Detailed Design**:
- **Collection**: Agents, SDKs, integrations
- **Ingestion**: High-throughput ingestion
- **Storage**: Time-series DB, log storage
- **Query**: Fast queries, aggregations
- **Alerting**: Real-time alerting, notifications

**Trade-offs**:
- **Retention**: Longer retention vs cost
- **Resolution**: Higher resolution vs storage
- **Query Speed**: Faster queries vs cost

---

## 📝 Datadog Interview Tips

1. **Observability**: Metrics, logs, traces (three pillars)
2. **Time-Series**: Time-series databases
3. **Scale**: Millions of data points per second
4. **Query Performance**: Fast queries essential
5. **Real-Time**: Real-time monitoring and alerting

---

## 🔗 Related Resources

- [Datadog LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Log Ingestion Systems](../../../02-HLD-Questions/Scaling-Systems/Questions.md#6-design-a-log-ingestion-system-for-microservices)

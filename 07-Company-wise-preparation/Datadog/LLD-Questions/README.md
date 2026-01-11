# Datadog - Low-Level Design Questions

Datadog-specific LLD questions focused on observability and monitoring.

## Common LLD Questions at Datadog

### 1. Design Datadog Metrics Collection System

**Problem Statement**: Design a system that collects, stores, and queries metrics from millions of applications and services.

**Why This Question?**
- **Core Product**: Metrics are Datadog's core
- **Scale**: Millions of metrics per second
- **Time-Series**: Time-series data handling

**Key Design Patterns**:
- **Observer Pattern**: Metric collection
- **Strategy Pattern**: Different metric types
- **Factory Pattern**: Creating metric objects

**Key Entities**:
- `Metric`: Time-series metric
- `MetricType`: Counter, Gauge, Histogram
- `Tag`: Metric tags
- `TimeSeries`: Time-series data
- `Query`: Metric query

**Approach**:
1. Model metric and time-series entities
2. Metric collection and ingestion
3. Time-series storage
4. Metric querying
5. Aggregation and downsampling

**Edge Cases**:
- High cardinality metrics
- Metric ingestion failures
- Query performance
- Data retention
- Metric aggregation

---

## 📝 Datadog Interview Tips

1. **Observability**: Metrics, logs, traces
2. **Time-Series**: Time-series databases
3. **Scale**: Millions of metrics per second
4. **Query Performance**: Fast metric queries
5. **Data Retention**: Retention policies

---

## 🔗 Related Resources

- [Datadog HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Monitoring Systems](../../../02-HLD-Questions/Scaling-Systems/Questions.md#6-design-a-log-ingestion-system-for-microservices)

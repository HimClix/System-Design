# Databricks - High-Level Design Questions

Databricks-specific HLD questions focused on data analytics platform.

## Common HLD Questions at Databricks

### 1. Design Databricks (Data Analytics Platform)

**Problem Statement**: Design a unified data analytics platform that provides data processing, machine learning, and SQL analytics on large-scale data.

**Why This Question?**
- **Core Business**: Data analytics is Databricks' business
- **Scale**: Petabytes of data
- **Unified**: Data processing, ML, SQL

**Requirements**:
- Data processing (Spark)
- SQL analytics
- Machine learning
- Auto-scaling clusters
- Handle petabytes of data

**Scale Estimation**:
- **Data**: Petabytes
- **Queries**: Thousands concurrent
- **Users**: Thousands of users
- **Compute**: Auto-scaling clusters
- **Storage**: Petabytes

**High-Level Design**:
```
Users → SQL/Notebook Interface → Query Engine → Spark Clusters
                                      ↓
                                Storage (Delta Lake)
                                      ↓
                                ML Runtime
```

**Key Components**:
1. **Query Engine**: SQL and data processing
2. **Spark Clusters**: Distributed compute
3. **Storage**: Delta Lake (data lake)
4. **ML Runtime**: Machine learning
5. **Notebook Service**: Interactive notebooks

**Detailed Design**:
- **Processing**: Spark-based processing
- **Storage**: Delta Lake, data lake architecture
- **Compute**: Auto-scaling clusters
- **ML**: ML runtime, model training
- **SQL**: SQL analytics, data warehousing

**Trade-offs**:
- **Compute vs Cost**: More compute vs cost
- **Storage Format**: More formats vs complexity
- **Performance**: Faster queries vs cost

---

## 📝 Databricks Interview Tips

1. **Data Analytics**: Deep understanding of data analytics
2. **Spark**: Apache Spark knowledge
3. **Data Lakes**: Delta Lake, data lake architecture
4. **ML**: Machine learning workflows
5. **Scale**: Petabytes of data

---

## 🔗 Related Resources

- [Databricks LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Data Infrastructure](../../../02-HLD-Questions/Storage-Systems/Questions.md)

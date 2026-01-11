# Databricks - Low-Level Design Questions

Databricks-specific LLD questions focused on data analytics and Spark.

## Common LLD Questions at Databricks

### 1. Design Databricks Query Execution Engine

**Problem Statement**: Design a distributed query execution engine that can execute SQL and data processing queries across clusters efficiently.

**Why This Question?**
- **Core Product**: Query execution is Databricks' core
- **Distributed**: Distributed query execution
- **Performance**: Fast query performance

**Key Design Patterns**:
- **Strategy Pattern**: Different query execution strategies
- **Observer Pattern**: Query progress updates
- **Factory Pattern**: Creating query plans

**Key Entities**:
- `Query`: SQL/data processing query
- `QueryPlan`: Execution plan
- `Cluster`: Compute cluster
- `Task`: Query task
- `ResultSet`: Query results

**Approach**:
1. Parse query
2. Generate execution plan
3. Distribute tasks across cluster
4. Execute in parallel
5. Aggregate results

**Edge Cases**:
- Large result sets
- Query timeout
- Node failures
- Data skew
- Resource constraints

---

## 📝 Databricks Interview Tips

1. **Data Analytics**: Understanding of data analytics
2. **Spark**: Apache Spark knowledge
3. **Distributed Systems**: Query execution across nodes
4. **Performance**: Query optimization
5. **Scale**: Petabytes of data

---

## 🔗 Related Resources

- [Databricks HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Data Infrastructure](../../../02-HLD-Questions/Storage-Systems/Questions.md)

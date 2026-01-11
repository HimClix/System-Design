# Snowflake - Low-Level Design Questions

Snowflake-specific LLD questions focused on data warehouse and analytics.

## Common LLD Questions at Snowflake

### 1. Design Snowflake Query Engine

**Problem Statement**: Design a distributed query engine that can execute SQL queries across petabytes of data efficiently.

**Why This Question?**
- **Core Product**: Query engine is Snowflake's core
- **Distributed**: Distributed query execution
- **Performance**: Fast query performance

**Key Design Patterns**:
- **Strategy Pattern**: Different query execution strategies
- **Observer Pattern**: Query progress updates
- **Factory Pattern**: Creating query plans

**Key Entities**:
- `Query`: SQL query
- `QueryPlan`: Execution plan
- `QueryExecutor`: Query execution engine
- `DataPartition`: Data partition
- `ResultSet`: Query results

**Approach**:
1. Parse SQL query
2. Generate query plan
3. Distribute query across nodes
4. Execute in parallel
5. Aggregate results

**Edge Cases**:
- Large result sets
- Query timeout
- Node failures during execution
- Data skew
- Complex joins

---

## 📝 Snowflake Interview Tips

1. **Data Warehousing**: Understanding of data warehouse concepts
2. **Distributed Systems**: Query execution across nodes
3. **SQL**: Deep SQL knowledge
4. **Performance**: Query optimization
5. **Scale**: Petabytes of data

---

## 🔗 Related Resources

- [Snowflake HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Data Infrastructure](../../../02-HLD-Questions/Storage-Systems/Questions.md)

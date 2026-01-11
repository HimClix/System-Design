# Oracle - High-Level Design Questions

Oracle-specific HLD questions focused on database systems and cloud infrastructure.

## Common HLD Questions at Oracle

### 1. Design Oracle Database

**Problem Statement**: Design a relational database system that can store and query petabytes of data with ACID properties.

**Why This Question?**
- **Core Product**: Database is Oracle's main product
- **Scale**: Petabytes of data
- **ACID**: Transaction consistency critical

**Requirements**:
- Store and query data
- ACID transactions
- High availability
- Support for SQL
- Handle petabytes of data

**Scale Estimation**:
- **Data**: Petabytes
- **Queries**: Millions per day
- **Transactions**: Billions per day
- **Users**: Thousands of users
- **Storage**: Petabytes

**High-Level Design**:
```
Users → SQL Interface → Query Engine → Storage Engine
                            ↓
                      Transaction Manager
                            ↓
                      Buffer Pool
                            ↓
                      Disk Storage
```

**Key Components**:
1. **Query Engine**: SQL parsing and execution
2. **Transaction Manager**: ACID transactions
3. **Storage Engine**: Data storage
4. **Buffer Pool**: In-memory caching
5. **Index Manager**: Index management

**Detailed Design**:
- **Storage**: Row-based storage, B-trees
- **Transactions**: ACID properties, locking
- **Indexing**: B-tree indexes, hash indexes
- **Query Optimization**: Query planner, execution
- **Replication**: Master-slave, multi-master

**Trade-offs**:
- **Consistency**: Strong consistency vs performance
- **Storage**: Row-based vs column-based
- **Indexing**: More indexes vs write performance

---

## 📝 Oracle Interview Tips

1. **Database Systems**: Deep understanding of databases
2. **SQL**: Advanced SQL knowledge
3. **Transactions**: ACID properties, isolation levels
4. **Performance**: Query optimization, indexing
5. **Scalability**: Database scaling, replication

---

## 🔗 Related Resources

- [Oracle LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Storage Systems](../../../02-HLD-Questions/Storage-Systems/Questions.md)

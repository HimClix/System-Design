# Salesforce - Low-Level Design Questions

Salesforce-specific LLD questions focused on CRM and multi-tenant systems.

## Common LLD Questions at Salesforce

### 1. Design Salesforce Multi-Tenant Data Model

**Problem Statement**: Design a data model that supports multiple tenants (organizations) with data isolation and shared infrastructure.

**Why This Question?**
- **Core Architecture**: Multi-tenancy is Salesforce's architecture
- **Data Isolation**: Tenant data must be isolated
- **Scale**: Thousands of tenants

**Key Design Patterns**:
- **Strategy Pattern**: Different tenant isolation strategies
- **Factory Pattern**: Creating tenant-specific objects
- **Facade Pattern**: Tenant-aware API

**Key Entities**:
- `Tenant`: Salesforce organization
- `User`: Tenant user
- `Record`: Tenant data record
- `Schema`: Tenant schema
- `Permission`: Access permissions

**Approach**:
1. Model tenant and data entities
2. Implement data isolation (row-level security)
3. Tenant-aware queries
4. Schema management per tenant
5. Permission system

**Edge Cases**:
- Cross-tenant data access prevention
- Tenant schema changes
- Data migration between tenants
- Tenant deletion
- Performance with many tenants

---

### 2. Design Salesforce Workflow Engine

**Problem Statement**: Design a workflow engine that allows users to define business processes with triggers, actions, and conditions.

**Why This Question?**
- **Core Feature**: Workflows are essential
- **Business Logic**: Complex business rules
- **Automation**: Process automation

**Key Design Patterns**:
- **State Pattern**: Workflow states
- **Strategy Pattern**: Different action types
- **Chain of Responsibility**: Workflow steps

**Key Entities**:
- `Workflow`: Business workflow
- `Trigger`: Workflow trigger
- `Action`: Workflow action
- `Condition`: Workflow condition
- `Step`: Workflow step

**Approach**:
1. Model workflow and steps
2. Trigger evaluation
3. Condition checking
4. Action execution
5. Workflow state management

**Edge Cases**:
- Circular workflow dependencies
- Workflow execution failures
- Concurrent workflow triggers
- Workflow versioning
- Performance with many workflows

---

## 📝 Salesforce Interview Tips

1. **Multi-Tenancy**: Deep understanding of multi-tenant architecture
2. **CRM**: Understanding of CRM domain
3. **Data Isolation**: Row-level security, tenant isolation
4. **Workflows**: Business process automation
5. **Scale**: Thousands of tenants, millions of records

---

## 🔗 Related Resources

- [Salesforce HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [SaaS Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md)

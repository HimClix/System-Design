# Salesforce - High-Level Design Questions

Salesforce-specific HLD questions focused on CRM platform and multi-tenancy.

## Common HLD Questions at Salesforce

### 1. Design Salesforce (CRM Platform)

**Problem Statement**: Design a multi-tenant CRM platform that serves thousands of organizations with data isolation, customization, and high availability.

**Why This Question?**
- **Core Business**: CRM is Salesforce's business
- **Multi-Tenant**: Thousands of tenants
- **Customization**: Highly customizable

**Requirements**:
- Multi-tenant architecture
- Data isolation per tenant
- Customizable schemas
- High availability (99.9%+)
- Handle thousands of tenants

**Scale Estimation**:
- **Tenants**: 100K+ organizations
- **Users**: Millions of users
- **Records**: Billions of records
- **QPS**: 100K+ requests/second
- **Storage**: Petabytes of data

**High-Level Design**:
```
Users → API Gateway → Services → Multi-Tenant Database
              ↓
        Tenant Router
              ↓
        Data Isolation Layer
              ↓
        Customization Engine
```

**Key Components**:
1. **Tenant Router**: Route to tenant
2. **Data Service**: Multi-tenant data access
3. **Customization Service**: Schema customization
4. **Workflow Engine**: Business process automation
5. **API Service**: RESTful API

**Detailed Design**:
- **Multi-Tenancy**: Shared database, row-level security
- **Data Isolation**: Tenant ID in every record
- **Customization**: Metadata-driven schemas
- **Workflows**: Business process automation
- **API**: RESTful API, SOQL queries

**Trade-offs**:
- **Multi-Tenancy**: Shared vs isolated databases
- **Customization**: More customization vs complexity
- **Performance**: Tenant isolation vs query performance

---

## 📝 Salesforce Interview Tips

1. **Multi-Tenancy**: Deep understanding of multi-tenant architecture
2. **CRM**: Understanding of CRM domain
3. **Data Isolation**: Row-level security, tenant isolation
4. **Customization**: Metadata-driven customization
5. **Scale**: Thousands of tenants, billions of records

---

## 🔗 Related Resources

- [Salesforce LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [SaaS Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md)

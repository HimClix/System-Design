# Atlassian - High-Level Design Questions

Atlassian-specific HLD questions focused on collaboration platform.

## Common HLD Questions at Atlassian

### 1. Design Jira (Project Management Platform)

**Problem Statement**: Design a project management platform that supports issue tracking, workflows, and collaboration for teams.

**Why This Question?**
- **Core Business**: Jira is Atlassian's main product
- **Scale**: Millions of issues, thousands of projects
- **Complexity**: Workflows, custom fields

**Requirements**:
- Issue tracking
- Workflow management
- Custom fields
- Multi-project support
- Handle millions of issues

**Scale Estimation**:
- **Projects**: Millions of projects
- **Issues**: Billions of issues
- **Users**: Millions of users
- **QPS**: 50K+ requests/second
- **Storage**: Petabytes of data

**High-Level Design**:
```
Users → API Gateway → Services → Databases
              ↓
        Issue Service
              ↓
        Workflow Engine
              ↓
        Project Service
              ↓
        Search Service
```

**Key Components**:
1. **Issue Service**: Issue management
2. **Workflow Engine**: Workflow execution
3. **Project Service**: Project management
4. **Search Service**: Issue search
5. **Customization Service**: Custom fields

**Detailed Design**:
- **Issues**: Issue storage, relationships
- **Workflows**: State machines, transitions
- **Projects**: Multi-project support
- **Search**: Full-text search, JQL
- **Customization**: Metadata-driven custom fields

**Trade-offs**:
- **Workflows**: More flexibility vs complexity
- **Customization**: More customization vs performance
- **Search**: Faster search vs storage

---

## 📝 Atlassian Interview Tips

1. **Project Management**: Understanding of PM tools
2. **Workflows**: Complex workflow systems
3. **Multi-Tenant**: Support multiple organizations
4. **Collaboration**: Real-time collaboration
5. **Scale**: Millions of issues, projects

---

## 🔗 Related Resources

- [Atlassian LLD Questions](../LLD-Questions/)
- [General HLD Questions](../../../02-HLD-Questions/)
- [Task Management Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#7-design-a-task-management-system)

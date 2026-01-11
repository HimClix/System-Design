# Atlassian - Low-Level Design Questions

Atlassian-specific LLD questions focused on project management and collaboration tools.

## Common LLD Questions at Atlassian

### 1. Design Jira Issue Management System

**Problem Statement**: Design an issue tracking system for Jira that supports projects, issues, workflows, and custom fields.

**Why This Question?**
- **Core Product**: Jira is Atlassian's main product
- **Complexity**: Workflows, custom fields
- **Multi-Project**: Support multiple projects

**Key Design Patterns**:
- **State Pattern**: Issue states and workflows
- **Strategy Pattern**: Different workflow types
- **Observer Pattern**: Issue updates

**Key Entities**:
- `Project`: Jira project
- `Issue`: Issue/task
- `Workflow`: Issue workflow
- `CustomField`: Custom field
- `Transition`: Workflow transition

**Approach**:
1. Model project, issue, workflow entities
2. Workflow state management
3. Custom field support
4. Issue relationships
5. Multi-project support

**Edge Cases**:
- Complex workflows
- Custom field validation
- Issue dependencies
- Concurrent issue updates
- Large number of projects

---

### 2. Design Confluence Page System

**Problem Statement**: Design a wiki/documentation system that supports page creation, editing, versioning, and collaboration.

**Why This Question?**
- **Atlassian Product**: Confluence is core product
- **Collaboration**: Real-time collaboration
- **Versioning**: Page versioning

**Key Design Patterns**:
- **Memento Pattern**: Page versioning
- **Observer Pattern**: Page updates
- **Strategy Pattern**: Different content types

**Key Entities**:
- `Page`: Confluence page
- `Version`: Page version
- `Space`: Page space
- `Comment`: Page comment
- `Attachment`: Page attachment

**Approach**:
1. Model page and version entities
2. Page creation and editing
3. Version management
4. Collaboration features
5. Search and organization

**Edge Cases**:
- Concurrent page edits
- Large pages
- Version conflicts
- Page deletion
- Search performance

---

## 📝 Atlassian Interview Tips

1. **Project Management**: Understanding of PM tools
2. **Workflows**: Complex workflow systems
3. **Collaboration**: Real-time collaboration
4. **Multi-Tenant**: Support multiple organizations
5. **Scale**: Millions of issues, pages

---

## 🔗 Related Resources

- [Atlassian HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Task Management Systems](../../../01-LLD-Questions/Real-World-Systems/Questions.md#7-design-a-task-management-system)

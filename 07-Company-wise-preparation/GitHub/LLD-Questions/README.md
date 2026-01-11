# GitHub - Low-Level Design Questions

GitHub-specific LLD questions focused on developer tools and version control.

## Common LLD Questions at GitHub

### 1. Design GitHub Code Review System

**Problem Statement**: Design a code review system that allows developers to review pull requests, add comments, and approve changes.

**Why This Question?**
- **Core Feature**: Code review is essential
- **Collaboration**: Multi-developer collaboration
- **Version Control**: Git integration

**Key Design Patterns**:
- **Observer Pattern**: Review notifications
- **State Pattern**: Review states
- **Command Pattern**: Review operations

**Key Entities**:
- `PullRequest`: Code pull request
- `Review`: Code review
- `Comment`: Review comment
- `Reviewer`: Code reviewer
- `Approval`: Review approval

**Approach**:
1. Model pull request and review entities
2. Review creation and management
3. Comment system
4. Approval workflow
5. Integration with Git

**Edge Cases**:
- Concurrent reviews
- Code changes during review
- Review conflicts
- Large pull requests
- Review expiration

---

### 2. Design GitHub Issue Tracking System

**Problem Statement**: Design an issue tracking system that allows users to create, assign, and track issues and bugs.

**Why This Question?**
- **Core Feature**: Issue tracking is essential
- **Project Management**: Issue management
- **Integration**: Integration with code

**Key Design Patterns**:
- **State Pattern**: Issue states
- **Observer Pattern**: Issue updates
- **Strategy Pattern**: Different issue types

**Key Entities**:
- `Issue`: GitHub issue
- `Label`: Issue label
- `Assignee`: Issue assignee
- `Comment`: Issue comment
- `Milestone`: Project milestone

**Approach**:
1. Model issue and related entities
2. Issue creation and assignment
3. Label and milestone management
4. Comment system
5. Issue search and filtering

**Edge Cases**:
- Issue assignment conflicts
- Large number of issues
- Issue dependencies
- Issue closing/reopening
- Search performance

---

## 📝 GitHub Interview Tips

1. **Version Control**: Deep understanding of Git
2. **Developer Tools**: Code review, CI/CD
3. **Collaboration**: Multi-developer workflows
4. **Scale**: Millions of repositories, users
5. **API Design**: RESTful API, webhooks

---

## 🔗 Related Resources

- [GitHub HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Developer Tools](../../../01-LLD-Questions/Real-World-Systems/Questions.md)

# Microsoft - Low-Level Design Questions

Microsoft-specific LLD questions focused on productivity tools and cloud services.

## Common LLD Questions at Microsoft

### 1. Design Microsoft Teams Chat

**Problem Statement**: Design a chat system for Microsoft Teams supporting one-on-one chats, group chats, channels, and real-time messaging.

**Why This Question?**
- **Microsoft Product**: Teams is core Microsoft product
- **Real-Time**: Real-time messaging
- **Enterprise**: Enterprise features (channels, permissions)

**Key Design Patterns**:
- **Mediator Pattern**: Chat room mediating messages
- **Observer Pattern**: Message delivery notifications
- **State Pattern**: Message states

**Key Entities**:
- `Message`: Chat message
- `Chat`: Chat room (1-on-1, group, channel)
- `User`: Teams user
- `Channel`: Team channel
- `Thread`: Message thread

**Approach**:
1. Model chat, message, channel entities
2. Real-time delivery via WebSockets
3. Message persistence
4. Channel and thread management
5. Enterprise features (permissions, compliance)

**Edge Cases**:
- User offline (queue messages)
- Large group chats
- Channel permissions
- Message threading
- Compliance retention

---

### 2. Design Microsoft Outlook Calendar

**Problem Statement**: Design a calendar system that supports event creation, scheduling, reminders, and meeting coordination.

**Why This Question?**
- **Microsoft Product**: Outlook is widely used
- **Scheduling**: Complex scheduling logic
- **Integration**: Email, calendar integration

**Key Design Patterns**:
- **State Pattern**: Event states
- **Observer Pattern**: Reminder notifications
- **Strategy Pattern**: Different reminder strategies

**Key Entities**:
- `Event`: Calendar event
- `Calendar`: User calendar
- `Attendee`: Event attendee
- `Reminder`: Event reminder
- `Recurrence`: Recurring events

**Approach**:
1. Model calendar and events
2. Event creation and scheduling
3. Attendee management
4. Reminder system
5. Recurring events

**Edge Cases**:
- Time zone handling
- Recurring event exceptions
- Attendee conflicts
- Reminder delivery failures
- Calendar sharing permissions

---

## 📝 Microsoft Interview Tips

1. **Productivity Tools**: Office, Teams, Outlook
2. **Enterprise**: Enterprise features, compliance
3. **Cloud Services**: Azure, cloud infrastructure
4. **Collaboration**: Real-time collaboration
5. **Scale**: Enterprise scale

---

## 🔗 Related Resources

- [Microsoft HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)
- [Chat Applications](../../../01-LLD-Questions/Real-World-Systems/Questions.md#4-design-a-chat-application)

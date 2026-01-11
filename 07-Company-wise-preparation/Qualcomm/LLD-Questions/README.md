# Qualcomm - Low-Level Design Questions

Qualcomm-specific LLD questions focused on semiconductor and embedded systems.

## Common LLD Questions at Qualcomm

### 1. Design a Text Editor/Word Processor like Microsoft Word

**Problem Statement**: Design a text editor with features like text formatting, undo/redo, and document management.

**Why This Question?**
- **Qualcomm Question**: Asked in interviews
- **Memory Optimization**: Flyweight pattern for text
- **Performance**: Efficient text operations

**Key Design Patterns**:
- **Flyweight Pattern**: Memory-efficient text storage
- **Command Pattern**: Undo/redo operations
- **State Pattern**: Document states

**Key Entities**:
- `TextEditor`: Main editor
- `Document`: Document entity
- `Text`: Text content
- `Format`: Text formatting
- `Command`: Editor commands

**Approach**:
1. Model document and text
2. Implement flyweight pattern for text
3. Text formatting
4. Undo/redo functionality
5. Document management

**Edge Cases**:
- Large documents
- Memory constraints
- Concurrent edits
- Format conflicts
- Undo/redo stack limits

---

## 📝 Qualcomm Interview Tips

1. **Semiconductors**: Understanding of chip design
2. **Embedded Systems**: Low-level system programming
3. **Performance**: Memory and CPU optimization
4. **Real-Time Systems**: Real-time constraints
5. **Hardware**: Hardware-software interaction

---

## 🔗 Related Resources

- [Qualcomm HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)

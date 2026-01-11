# Apple - Low-Level Design Questions

Apple-specific LLD questions focused on consumer electronics and services.

## Common LLD Questions at Apple

### 1. Design Tic-Tac-Toe

**Problem Statement**: Design a tic-tac-toe game with move validation, win detection, and multiplayer support.

**Why This Question?**
- **Apple Question**: Asked in interviews
- **Game Logic**: Simple game logic
- **State Management**: Game state transitions

**Key Design Patterns**:
- **State Pattern**: Game states
- **Strategy Pattern**: Different game modes

**Key Entities**:
- `TicTacToeGame`: Main game
- `Board`: Game board (3x3)
- `Player`: Game player (X or O)
- `Move`: Game move
- `GameState`: Game state

**Approach**:
1. Model game board
2. Implement move validation
3. Win detection logic
4. Game state management
5. Multiplayer support

**Edge Cases**:
- Invalid moves
- Win conditions (rows, columns, diagonals)
- Draw condition
- Concurrent moves
- Game reset

---

## 📝 Apple Interview Tips

1. **Consumer Products**: Understanding of consumer electronics
2. **iOS/macOS**: Platform-specific knowledge
3. **Performance**: High-performance applications
4. **User Experience**: Focus on UX
5. **Privacy**: Privacy and security important

---

## 🔗 Related Resources

- [Apple HLD Questions](../HLD-Questions/)
- [General LLD Questions](../../../01-LLD-Questions/)

# Ex3 - Pac-Man Game
## Introduction to Computer Science - Ariel University

---

## Quick Start

1. **Run the game:** Double-click `Ex3_3.jar` (or run `java -jar Ex3_3.jar`)
2. **Controls:**
   - `SPACE` - Start/Pause game
   - `W` - Move UP
   - `A` - Move LEFT
   - `S` or `X` - Move DOWN
   - `D` - Move RIGHT
   - `C` - Toggle cyclic mode (wrap-around edges)
   - `H` - Help

---

## Project Structure

### Client Side (Pac-Man AI)

| Class | Description |
|-------|-------------|
| `Ex3Algo` | AI algorithm using BFS pathfinding and safety scoring |
| `Ex3Main` | Entry point using teacher's game server |
| `Ex3MainPart3` | Entry point using custom server (MyPacmanGame) |
| `ManualAlgo` | WASD keyboard control for manual play |
| `GameInfo` | Configuration constants (level, seed, speed) |

### Server Side (Game Engine)

| Class | Description |
|-------|-------------|
| `MyPacmanGame` | Custom game server - board, movement, collisions, rendering |
| `MyGhost` | Ghost entity with position, type, eatable state |
| `GameMenu` | Menu system with settings and level selection |
| `maze.txt` | External maze file (editable) |

### Map Utilities (from Ex2)

| Class | Description |
|-------|-------------|
| `Map` | BFS pathfinding, flood fill, distance maps |
| `Index2D` | 2D coordinate class |
| `Map2D` | Interface for 2D map operations |
| `Pixel2D` | Interface for 2D coordinates |

### Tests

| Class | Description |
|-------|-------------|
| `Ex3AlgoTest` | Tests for AI algorithm |
| `Index2DTest` | Tests for coordinate class |
| `MapTest` | Tests for map operations |

---

## Algorithm Overview

The Pac-Man AI uses three main strategies:

1. **Ghost Memory** - Remembers ghost positions for last 3 turns
2. **Move Categorization** - Safe / Risky / Desperate based on ghost distance
3. **Scoring System** - Balances survival vs dot collection

---

## Maze File Format

Edit `maze.txt` to customize:
```
# 0=dot, 1=wall, 2=empty, 3=power pellet
1 1 1 1 1
1 3 0 3 1
1 0 0 0 1
1 1 1 1 1
```

---

## Configuration

In `GameInfo.java`:
```java
CASE_SCENARIO = 4;    // Level (0-4)
DT = 100;             // Speed (lower = faster)
CYCLIC_MODE = true;   // Wrap-around edges
```

---

## Files

- `Ex3_2.jar` - Client solution (AI + teacher's server)
- `Ex3_3.jar` - Full solution (AI + custom server)
- `Ex3_all_src.zip` - All source code
- `Ex3_docs.zip` - Documentation

# PathfindingAlgorithm

A dynamic, interactive pathfinding visualization tool built with Python and Pygame.

## About the Algorithm

This application implements a **Heuristic-Driven Weighted A*** (Ağırlıklı A*) algorithm that strongly mimics the behavior of **Greedy Best-First Search (Açgözlü En İyi İlk Arama)**. 

Unlike standard A* which expands somewhat evenly in all directions like a ripple, this implementation uses a heavy heuristic weight (`WEIGHT = 5.0`). This gives the algorithm "agent-like" behavior:
- **Target-Oriented:** The agent knows the location of the target from the beginning and moves in a straight line directly towards it.
- **Intelligent Backtracking:** If the agent encounters a dead end or an obstacle, it doesn't give up. It naturally backtracks to the previous valid node it passed through, recalculates the shortest path from that point, and continues its search.

This provides a highly visual, realistic "maze-solving" effect where you can watch the algorithm hit walls, fill up dead-ends, and maneuver around obstacles to find the target.

## Technologies Used
- **Python:** Core programming language.
- **Pygame:** Used for rendering the grid, colors, and handling user inputs (mouse clicks and keyboard events).

## How to Use
1. **Left Click:** 
   - First click places the **Start Node** (Blue).
   - Second click places the **Target Node** (Red).
   - Subsequent clicks place **Obstacles/Walls** (Black). You can click and drag to draw walls.
2. **Right Click:** Erases any node (Start, Target, or Wall).
3. **Spacebar:** Starts the pathfinding algorithm.
4. **'C' Key:** Clears the entire board.

## Installation
Make sure you have Python installed. Then, install the required Pygame library:
```bash
pip install pygame
```
Run the script:
```bash
python Pathfinding.py
```

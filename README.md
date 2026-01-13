# Pathfinding Visualizer

A web-based tool to visualize how various graph search algorithms work. This project demonstrates how the pathfinding algorithms explore a grid, handle obstacles, and determine the shortest path between two points.

**You can access the project here: (https://shonithshaik.github.io/Pathfinding-Visualizer/)**

---

## Features
* **Interactive Grid:** Click and drag to create walls and move the start and target nodes dynamically.
* **Algorithm Comparison:** Visualize how different heuristics and search patterns explore the grid.
* **Real-time Speed Control:** Adjust the visualization speed to see the step-by-step expansion.

---

## Algorithms Implemented

Some of the algorithms implemented are: 

**Dijkstra's Algorithm** (weighted): the father of pathfinding algorithms; guarantees the shortest path

**A* Search** (weighted): arguably the best pathfinding algorithm; uses heuristics to guarantee the shortest path much faster than Dijkstra's Algorithm

**Greedy Best-first Search** (weighted): a faster, more heuristic-heavy version of A*; does not guarantee the shortest path

**Swarm Algorithm** (weighted): a mixture of Dijkstra's Algorithm and A*; does not guarantee the shortest-path

**Convergent Swarm Algorithm** (weighted): the faster, more heuristic-heavy version of Swarm; does not guarantee the shortest path

**Bidirectional Swarm Algorithm** (weighted): Swarm from both sides; does not guarantee the shortest path

**Breath-first Search** (unweighted): a great algorithm; guarantees the shortest path

**Depth-first Search** (unweighted): a very bad algorithm for pathfinding; does not guarantee the shortest path



On top of the pathfinding algorithms listed above, I implemented a **Recursive Division** Maze Generation algorithm.

---

## Algorithm Performance

| Algorithm | Type | Guarantees Shortest Path? |
| :--- | :--- | :--- |
| **A* Search** | Weighted | Yes |
| **BFS** | Unweighted | Yes |
| **Greedy Best-First** | Weighted | No |
| **Swarm** | Weighted | Yes |
| **Bidirectional Swarm** | Weighted | Yes |
| **DFS** | Unweighted | No |


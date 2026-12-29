# CSA1706 – Artificial Intelligence

This repository contains five lab experiments demonstrating **Breadth-First Search (BFS)** and **Depth-First Search (DFS)** traversal using predefined adjacency-list graphs. Each experiment starts from a fixed node and displays the corresponding traversal order.

## Repository Structure

```text
CSA1706_ARTIFICIAL_INTELLIGENCE/
│
├── Lab Experiments/
│   ├── BFS_DFS_1.py
│   ├── BFS_DFS_2.py
│   ├── BFS_DFS_3.py
│   ├── BFS_DFS_4.py
│   └── BFS_DFS_5.py
│
└── README.md
```

## Lab Experiments

### 1. Breadth-First Search (BFS)

BFS is a graph traversal algorithm that explores nodes level by level, visiting all neighboring nodes before moving to the next level.

- Uses a **Queue (FIFO)** data structure.
- Visits nodes in order of their distance from the starting node.
- Avoids visiting nodes that have already been visited or added to the queue.

**Algorithm:**

```text
ALGORITHM BFS(graph, start)
BEGIN
    INITIALIZE visited as empty
    INITIALIZE queue as [start]

    WHILE queue is not empty DO
        READ node from the front of queue

        IF node is not in visited THEN
            Add node to visited

            FOR EACH neighbor of node DO
                IF neighbor is not in visited AND
                   neighbor is not in queue THEN
                    Add neighbor to the end of queue
                END IF
            END FOR
        END IF
    END WHILE

    PRINT visited
END
```

### 2. Depth-First Search (DFS)

DFS is a graph traversal algorithm that explores one path as deeply as possible before backtracking to explore other paths.

- Uses a **Stack (LIFO)** data structure.
- Marks a node as visited when it is removed from the stack.
- Pushes neighboring nodes in reverse order to maintain the intended traversal order, except in Experiment 4, where neighbors are pushed in their listed order.

**Algorithm:**

```text
ALGORITHM DFS(graph, start)
BEGIN
    INITIALIZE visited as empty
    INITIALIZE stack as [start]

    WHILE stack is not empty DO
        READ node from the top of stack

        IF node is not in visited THEN
           

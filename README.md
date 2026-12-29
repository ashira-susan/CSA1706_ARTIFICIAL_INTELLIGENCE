# CSA1706: Artificial Intelligence

This repository contains five lab experiments demonstrating Breadth-First Search (BFS) and Depth-First Search (DFS) traversal on predefined adjacency-list graphs. Each experiment starts from a fixed node and prints the traversal order.

## Repository Tree

```text
.
├── Lab Experiments/
│   ├── BFS_DFS_1.py
│   ├── BFS_DFS_2.py
│   ├── BFS_DFS_3.py
│   ├── BFS_DFS_4.py
│   └── BFS_DFS_5.py
└── README.md

Lab Experiments   
Breadth-First Search (BFS)   
BFS uses a queue to visit nodes in order of distance from the starting node. It skips nodes already visited and avoids adding a neighbor that is already queued.   

Plaintext
ALGORITHM BFS(graph, start)
BEGIN
  INITIALIZE visited as empty
  INITIALIZE queue as [start]

  WHILE queue is not empty DO
    READ node from the front of queue
    IF node is not in visited THEN
      Add node to visited
      FOR EACH neighbor of node DO
        IF neighbor is not in visited AND neighbor is not in queue THEN
          Add neighbor to the end of queue
        END IF
      END FOR
    END IF
  END WHILE

  PRINT visited
END
Depth-First Search (DFS)   
DFS uses a stack to follow one path as far as possible before backtracking. It marks a node visited when removing it from the stack. The experiments push neighbors in reverse order, except Experiment 4, which pushes them in listed order.   

Plaintext
ALGORITHM DFS(graph, start)
BEGIN
  INITIALIZE visited as empty
  INITIALIZE stack as [start]

  WHILE stack is not empty DO
    READ node from the top of stack
    IF node is not in visited THEN
      Add node to visited
      FOR EACH neighbor of node in the experiment's push order DO
        IF neighbor is not in visited THEN
          Add neighbor to the top of stack
        END IF
      END FOR
    END IF
  END WHILE

  PRINT visited
END
How to Run   
Bash
git clone [https://github.com/ashira-susan/CSA1706_ARTIFICIAL_INTELLIGENCE.git](https://github.com/ashira-susan/CSA1706_ARTIFICIAL_INTELLIGENCE.git)
cd CSA1706_ARTIFICIAL_INTELLIGENCE

python "Lab Experiments/BFS_DFS_1.py"
python "Lab Experiments/BFS_DFS_2.py"
python "Lab Experiments/BFS_DFS_3.py"
python "Lab Experiments/BFS_DFS_4.py"
python "Lab Experiments/BFS_DFS_5.py"

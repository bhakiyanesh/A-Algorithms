# A-Algorithms
# Aim 
To implement the A* and Memory Bounded A* algorithms for optimal pathfinding in a 
graph using heuristics 
 
# Algorithm: A* Search 
1. Initialize the open list with the start node. 

2. Create a closed list to store explored nodes. 

3. While the open list is not empty: 

 Choose the node with the lowest f(n) = g(n) + h(n). 

 If it’s the goal node, return the path. 

 Else, expand it and calculate f(n) for its neighbors. 

 Add unexplored neighbors to the open list. 

4. Repeat until the goal is reached or the list is empty. 
 
# Program:  
```C
from queue import PriorityQueue 
graph = { 
    'A': [('B', 1), ('C', 3)], 
    'B': [('D', 1), ('E', 5)], 
    'C': [('F', 6)], 
    'D': [('G', 2)], 
    'E': [('G', 2)], 
    'F': [('G', 1)], 
    'G': [] 
} 
heuristic = { 
    'A': 7, 
    'B': 6, 
    'C': 2, 
    'D': 1, 
    'E': 0, 
    'F': 1, 
    'G': 0 
} 
def a_star(start, goal): 
    pq = PriorityQueue() 
    pq.put((0, start, [start]))  # (f, current_node, path) 
    visited = set() 
    while not pq.empty(): 
        cost, node, path = pq.get() 
        if node in visited: 
            continue 
        visited.add(node) 
 
        if node == goal: 
            print("Path:", path) 
            return 
        for neighbor, weight in graph[node]: 
            if neighbor not in visited: 
                g = len(path)  # assuming unit cost for each step 
                h = heuristic[neighbor] 
                f = g + h 
                pq.put((f, neighbor, path + [neighbor])) 
a_star('A', 'G') 
 ```

# Output: 
```
Path: ['A', 'C', 'F', 'G'] 
 ```

 
 
# Result 
The A* algorithm was successfully implemented for finding an optimal path in a graph using 
a heuristic function.

---
title: "DFS"
description: "Depth-First Search"
pubDate: 2026-11-27
tags: ["C++", "algorithms", "dfs"]
lang: "en"
lessonNumber: 3
subcategory: "algorithms"
author: "Stanislav Talanov"
---
<span style="color: #089c00ff;">Depth-First Search</span> | <span style="color: #7da8e1ff;">Поиск в глубину</span> — is a graph traversal algorithm that explores each branch `as deep as possible` before backtracking. Starting from the start vertex, the algorithm goes to the first unvisited neighbor, then to its first unvisited neighbor, and so on until it reaches a dead end. After that, it backtracks to the previous vertex, and the process repeats for the remaining neighbors.

Imagine walking through a maze, always choosing the left turn, and going until you hit a wall. Then you return to the last intersection and try another path — that's how DFS explores a graph.

<details>
    <summary>Typical DFS implementation code (recursive)</summary>

``` c++
    // DFS implementation (recursive)

    #include <iostream>
    #include <vector>

    using namespace std;

    void dfs(int v, vector<vector<int>>& graph, vector<bool>& visited) 
    {
        visited[v] = true;
        cout << v << " ";

        for (int neighbor : graph[v]) 
        {
            if (!visited[neighbor]) 
            {
                dfs(neighbor, graph, visited);
            }
        }
    }

    int main() {
        // Graph: 0-1, 0-2, 1-3, 2-3
        vector<vector<int>> graph = 
        {
            {1, 2},
            {0, 3},
            {0, 3},
            {1, 2}
        };
        
        vector<bool> visited(graph.size(), false);
        dfs(0, graph, visited); // Output: 0 1 3 2
        return 0;
    }
```
</details>

## Details

### Key properties
- Uses a stack (`LIFO`): last in — first out. In the recursive implementation, the call stack is used implicitly.
- **Does not guarantee** the shortest path in unweighted graphs (unlike BFS).
- Complexity: `O(V + E)` (`V` — vertices, `E` — edges).

### How it works (step by step)
1. Mark the current vertex `v` as visited and process it.
2. For each neighbor `u` of vertex `v`:
   - If `u` is not visited, recursively call `dfs(u)`.
3. If vertex `v` has no unvisited neighbors left, backtrack to the calling vertex.

### Where it's used
- <span style="color: #7da8e1ff;">Connectivity check</span>: determining whether a path exists between two vertices.
- <span style="color: #7da8e1ff;">Cycle detection</span>: finding cycles in a graph (using vertex colors: white, gray, black).
- <span style="color: #7da8e1ff;">Topological sorting</span>: ordering vertices of a directed acyclic graph.
- <span style="color: #7da8e1ff;">Finding strongly connected components</span>: Kosaraju's algorithm.
- <span style="color: #7da8e1ff;">Maze generation and puzzle solving</span>: backtracking.

### Difference from BFS (breadth-first search)
- <span style="color: #089c00ff;">DFS</span> uses a `stack` (or recursion), goes `deep`, and **does not guarantee** the shortest path.
- <span style="color: #089c00ff;">BFS</span> uses a `queue`, searches `wide`, and `guarantees` the shortest path in an unweighted graph.

<br>

## Example LeetCode problems

Let's go through 3 typical LeetCode problems — from easy to medium. For each one, I've provided the key idea, the code, and a brief explanation.

### 1. LeetCode 200 — Number of Islands (Medium)

<span style="color: #1fb3f3ff;">[🔗 leetcode link](https://leetcode.com/problems/number-of-islands/description/)</span><br>
<span style="color: #f31fdaff;">Problem:</span><br>Given a 2D grid `grid` of `'1'` (land) and `'0'` (water). An island is a group of land cells connected 4-directionally. Return the number of islands.

<span style="color: #089c00ff;">Solution:</span><br>Scan the grid. As soon as we find a `'1'`, increment the counter and run DFS to "sink" the entire island (mark all connected cells as visited).

<details>
    <summary>Solution code</summary>

```cpp
class Solution {
public:
    void dfs(vector<vector<char>>& grid, int r, int c) 
    {
        int rows = grid.size();
        int cols = grid[0].size();
        
        if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == '0') {
            return;
        }
        
        grid[r][c] = '0'; // "Sink" the cell
        
        dfs(grid, r + 1, c); 
        dfs(grid, r - 1, c); 
        dfs(grid, r, c + 1); 
        dfs(grid, r, c - 1); 
    }
    
    int numIslands(vector<vector<char>>& grid) 
    {
        if (grid.empty() || grid[0].empty()) return 0;
        
        int rows = grid.size();
        int cols = grid[0].size();
        int islands = 0;
        
        for (int r = 0; r < rows; r++) 
        {
            for (int c = 0; c < cols; c++) 
            {
                if (grid[r][c] == '1') 
                {
                    islands++;
                    dfs(grid, r, c);
                }
            }
        }
        return islands;
    }
};
```
</details><br>

<span style="color: #ea6500ff;">Complexity: </span>`O(N×M)` — each cell is visited at most once.

---

### 2. LeetCode 695 — Max Area of Island (Medium)

<span style="color: #1fb3f3ff;">[🔗 leetcode link](https://leetcode.com/problems/max-area-of-island/description/)</span><br>

<span style="color: #f31fdaff;">Problem:</span><br>Given a binary matrix `grid`. An island is a group of connected `1`s. The area of an island is the number of cells with `1`. Return the maximum area of an island. If there are no islands — return `0`.

<span style="color: #089c00ff;">Solution:</span><br>Similar to the previous problem, but instead of counting the number of islands, DFS returns the area of each island. We track the maximum.

<details>
    <summary>Solution code</summary>

```cpp
class Solution {
public:
    int dfs(vector<vector<int>>& grid, int r, int c) 
    {
        int rows = grid.size();
        int cols = grid[0].size();
        
        if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == 0) {
            return 0;
        }
        
        grid[r][c] = 0; // Mark as visited
        
        int area = 1;
        area += dfs(grid, r + 1, c);
        area += dfs(grid, r - 1, c);
        area += dfs(grid, r, c + 1);
        area += dfs(grid, r, c - 1);
        
        return area;
    }
    
    int maxAreaOfIsland(vector<vector<int>>& grid) 
    {
        if (grid.empty() || grid[0].empty()) return 0;
        
        int rows = grid.size();
        int cols = grid[0].size();
        int maxArea = 0;
        
        for (int r = 0; r < rows; r++) 
        {
            for (int c = 0; c < cols; c++) 
            {
                if (grid[r][c] == 1) 
                {
                    maxArea = max(maxArea, dfs(grid, r, c));
                }
            }
        }
        return maxArea;
    }
};
```
</details><br>

<span style="color: #ea6500ff;">Complexity: </span> `O(N×M)` — each cell is visited once.<br>
<span style="color: #04cef7ff;">Key trick: </span>DFS returns the accumulated area, which lets us elegantly sum up the size of a component.

---

### 3. LeetCode 133 — Clone Graph (Medium)

<span style="color: #1fb3f3ff;">[🔗 leetcode link](https://leetcode.com/problems/clone-graph/description/)</span><br>

<span style="color: #f31fdaff;">Problem:</span><br>Given a node `node` of a connected undirected graph. Return a deep copy (clone) of the graph. Each node contains a value `val` and a list of neighbors `neighbors`.

<span style="color: #089c00ff;">Solution:</span><br>DFS using a hash table (`unordered_map`) that stores the mapping between an original node and its clone. When visiting a node, if it's not yet in the table, create a clone and recursively clone all neighbors.

<details>
    <summary>Solution code</summary>

```cpp
class Solution {
public:
    unordered_map<Node*, Node*> cloned;
    
    Node* dfs(Node* node) 
    {
        if (!node) return nullptr;
        
        // If the node is already cloned, return its copy
        if (cloned.count(node)) {
            return cloned[node];
        }
        
        // Create a new clone node
        Node* copy = new Node(node->val);
        cloned[node] = copy;
        
        // Recursively clone the neighbors
        for (Node* neighbor : node->neighbors) {
            copy->neighbors.push_back(dfs(neighbor));
        }
        
        return copy;
    }
    
    Node* cloneGraph(Node* node) 
    {
        return dfs(node);
    }
};
```
</details><br>

<span style="color: #ea6500ff;">Complexity: </span> `O(V + E)`, where `V` — number of vertices, `E` — number of edges. Each node and each edge is processed once.

---

## Useful techniques for using DFS on LeetCode problems

- <span style="color: #0d8c2aff;">Visited</span> — for graphs use `unordered_set` or `vector<bool>`; for grids, modify the matrix itself (replace with `'0'` or `0`) or use a separate `vector<vector<bool>>`.
- <span style="color: #0d8c2aff;">Don't forget backtracking</span> — in enumeration problems (e.g., Word Search), after the recursive call you must restore the cell's original state.
- <span style="color: #0d8c2aff;">Call stack</span> — recursive DFS can cause stack overflow on large graphs (e.g., a 1000×1000 grid). In such cases, use iterative DFS with an explicit `stack`.
- <span style="color: #0d8c2aff;">Vertex colors</span> — for cycle detection use three colors: white (unvisited), gray (in progress), black (processed). If during traversal from a gray vertex we reach another gray vertex — a cycle is found.
- <span style="color: #0d8c2aff;">DFS on grids</span> — don't forget the boundaries (`r < 0 || r >= rows || c < 0 || c >= cols`) and the visit condition check (`grid[r][c] == '0'` or `visited[r][c]`).
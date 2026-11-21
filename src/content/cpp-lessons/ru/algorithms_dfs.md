---
title: "DFS"
description: "Поиск в глубину"
pubDate: 2026-06-27
tags: ["C++", "algorithms", "dfs"]
lang: "ru"
lessonNumber: 3
subcategory: "algorithms"
author: "Stanislav Talanov"
---
<span style="color: #089c00ff;">Depth-First Search</span> | <span style="color: #7da8e1ff;">Поиск в глубину</span> — это алгоритм обхода графа, который исследует каждую ветвь `как можно глубже`, прежде чем вернуться назад. Начиная со стартовой вершины, алгоритм идёт по первому непосещённому соседу, затем по его первому непосещённому соседу и так далее, пока не достигнет тупика. После этого происходит возврат (backtracking) к предыдущей вершине, и процесс повторяется для оставшихся соседей.

Представьте, что вы идёте по лабиринту, всегда выбирая левый поворот, и идёте до тех пор, пока не упрётесь в стену. Тогда вы возвращаетесь к последнему перекрёстку и пробуете другой путь — так DFS исследует граф.

<details>
    <summary>Код типовой реализации DFS (рекурсивный)</summary>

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
        // Граф: 0-1, 0-2, 1-3, 2-3
        vector<vector<int>> graph = 
        {
            {1, 2},
            {0, 3},
            {0, 3},
            {1, 2}
        };
        
        vector<bool> visited(graph.size(), false);
        dfs(0, graph, visited); // Вывод: 0 1 3 2
        return 0;
    }
```
</details>

## Детали

### Ключевые свойства
- Использует стек (`LIFO`): последние вошли — первые вышли. При рекурсивной реализации стек вызовов используется неявно .
- **Не гарантирует** кратчайший путь в невзвешенных графах (в отличие от BFS).
- Сложность: `O(V + E)` (`V` — вершины, `E` — рёбра) .

### Как работает (по шагам)
1. Пометить текущую вершину `v` как посещённую и обработать её.
2. Для каждого соседа `u` вершины `v`:
   - Если `u` не посещён, рекурсивно запустить `dfs(u)`.
3. Если у вершины `v` не осталось непосещённых соседей, происходит возврат к вызывающей вершине .

### Где применяется
- <span style="color: #7da8e1ff;">Проверка связности</span>: определение, существует ли путь между двумя вершинами.
- <span style="color: #7da8e1ff;">Поиск циклов</span>: обнаружение циклов в графе (с использованием цветов вершин: белый, серый, чёрный) .
- <span style="color: #7da8e1ff;">Топологическая сортировка</span>: упорядочивание вершин ориентированного ациклического графа.
- <span style="color: #7da8e1ff;">Поиск компонент сильной связности</span>: алгоритм Косараю.
- <span style="color: #7da8e1ff;">Генерация лабиринтов и решение головоломок</span>: перебор с возвратом (backtracking).

### Отличие от BFS (поиск в ширину)
- <span style="color: #089c00ff;">DFS</span> использует `стек` (или рекурсию), уходит `вглубь` и **не гарантирует** кратчайший путь .
- <span style="color: #089c00ff;">BFS</span> использует `очередь`, ищет `вширь` и `гарантирует` кратчайший путь в невзвешенном графе.

<br>

## Пример задач с leetcode

Разберём 3 типовые задачи с LeetCode — от простой к средней. Для каждой я привел ключевую идею, код и краткое пояснение.

### 1. LeetCode 200 — Number of Islands (Medium)

<span style="color: #1fb3f3ff;">[🔗 ссылка на leetcode](https://leetcode.com/problems/number-of-islands/description/)</span><br>
<span style="color: #f31fdaff;">Условие:</span><br>Дана двумерная сетка `grid` из `'1'` (земля) и `'0'` (вода). Остров — это группа связанных по 4 сторонам клеток земли. Вернуть количество островов.

<span style="color: #089c00ff;">Решение:</span><br>Сканируем сетку. Как только находим `'1'`, увеличиваем счётчик и запускаем DFS, чтобы «затопить» весь остров (пометить все связанные клетки как посещённые) .

<details>
    <summary>Код решения</summary>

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
        
        grid[r][c] = '0'; // "Затапливаем" клетку
        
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

<span style="color: #ea6500ff;">Сложность: </span>`O(N×M)` — каждая клетка посещается не более одного раза.

---

### 2. LeetCode 695 — Max Area of Island (Medium)

<span style="color: #1fb3f3ff;">[🔗 ссылка на leetcode](https://leetcode.com/problems/max-area-of-island/description/)</span><br>

<span style="color: #f31fdaff;">Условие:</span><br>Дана бинарная матрица `grid`. Остров — это группа связанных `1`. Площадь острова — количество клеток с `1`. Вернуть максимальную площадь острова. Если островов нет — вернуть `0`.

<span style="color: #089c00ff;">Решение:</span><br>Похоже на предыдущую задачу, но вместо подсчёта количества островов DFS возвращает площадь каждого острова. Мы отслеживаем максимум .

<details>
    <summary>Код решения</summary>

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
        
        grid[r][c] = 0; // Помечаем как посещённую
        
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

<span style="color: #ea6500ff;">Сложность: </span> `O(N×M)` — каждая клетка посещается один раз.<br>
<span style="color: #04cef7ff;">Ключевая фишка: </span>DFS возвращает накопленную площадь, что позволяет элегантно суммировать размер компоненты.

---

### 3. LeetCode 133 — Clone Graph (Medium)

<span style="color: #1fb3f3ff;">[🔗 ссылка на leetcode](https://leetcode.com/problems/clone-graph/description/)</span><br>

<span style="color: #f31fdaff;">Условие:</span><br>Дан узел `node` связного неориентированного графа. Вернуть глубокую копию (клон) графа. Каждый узел содержит значение `val` и список соседей `neighbors`.

<span style="color: #089c00ff;">Решение:</span><br>DFS с использованием хеш-таблицы (`unordered_map`), которая хранит соответствие между оригинальным узлом и его клоном. При посещении узла, если его ещё нет в таблице, создаём клон и рекурсивно клонируем всех соседей .

<details>
    <summary>Код решения</summary>

```cpp
class Solution {
public:
    unordered_map<Node*, Node*> cloned;
    
    Node* dfs(Node* node) 
    {
        if (!node) return nullptr;
        
        // Если узел уже склонирован, возвращаем его копию
        if (cloned.count(node)) {
            return cloned[node];
        }
        
        // Создаём новый узел-клон
        Node* copy = new Node(node->val);
        cloned[node] = copy;
        
        // Рекурсивно клонируем соседей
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

<span style="color: #ea6500ff;">Сложность: </span> `O(V + E)`, где `V` — количество вершин, `E` — количество рёбер. Каждый узел и каждое ребро обрабатываются один раз.

---

## Полезные приёмы для использования DFS на задачах Leetcode

- <span style="color: #0d8c2aff;">Посещённые</span> — для графов используйте `unordered_set` или `vector<bool>`, для сеток — модификацию самой матрицы (замена на `'0'` или `0`) или отдельный `vector<vector<bool>>` .
- <span style="color: #0d8c2aff;">Не забывайте про возврат (backtracking)</span> — в задачах на перебор (например, Word Search) после рекурсивного вызова необходимо восстановить исходное состояние клетки .
- <span style="color: #0d8c2aff;">Стек вызовов</span> — рекурсивный DFS может привести к переполнению стека на больших графах (например, сетка 1000×1000). В таких случаях используйте итеративный DFS с явным `stack` .
- <span style="color: #0d8c2aff;">Цвета вершин</span> — для поиска циклов используйте три цвета: белый (не посещён), серый (в процессе обработки), чёрный (обработан). Если при обходе из серой вершины мы попадаем в серую — найден цикл .
- <span style="color: #0d8c2aff;">DFS на сетках</span> — не забывайте про границы (`r < 0 || r >= rows || c < 0 || c >= cols`) и проверку условия посещения (`grid[r][c] == '0'` или `visited[r][c]`).
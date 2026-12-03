 Practical 9: Prim's Algorithm (Greedy MST)
Greedy vertex-based algorithm to construct Minimum Spanning Tree using Min-Heap priority queue.

Approach	Best Case	Average Case	Worst Case	Auxiliary Space	Paradigm	Script
Prim's Algorithm	
O
(
E
log
⁡
V
)
O
(
E
log
⁡
V
)
O
(
E
log
⁡
V
)
O
(
V
+
E
)
Greedy Choice	prims_algorithm.py
🔟 Practical 10: Kruskal's Algorithm (Greedy MST with DSU)
Greedy edge-based algorithm to construct Minimum Spanning Tree using Disjoint Set Union (DSU) data structure.

Approach	Best Case	Average Case	Worst Case	Auxiliary Space	Paradigm	Script
Kruskal's Algorithm	
O
(
E
log
⁡
E
)
O
(
E
log
⁡
E
)
O
(
E
log
⁡
E
)
O
(
V
+
E
)
Greedy Choice	kruskals_algorithm.py
1️⃣1️⃣ Practical 11: Floyd-Warshall Algorithm (All-Pairs Shortest Path)
Dynamic Programming algorithm to compute all-pairs shortest paths on weighted directed graphs.

Approach	Best Case	Average Case	Worst Case	Auxiliary Space	Paradigm	Script
Floyd-Warshall (DP)	
O
(
V
3
)
O
(
V
3
)
O
(
V
3
)
O
(
V
2
)
Dynamic Programming	floyd_warshall.py
1️⃣2️⃣ Practical 12: Travelling Salesman Problem (Held-Karp DP)
Dynamic Programming algorithm utilizing bitmask state representation to solve TSP in exponential time.

Approach	Best Case	Average Case	Worst Case	Auxiliary Space	Paradigm	Script
Held-Karp (Bitmask DP)	
O
(
N
2
⋅
2
N
)
O
(
N
2
⋅
2
N
)
O
(
N
2
⋅
2
N
)
O
(
N
⋅
2
N
)
Dynamic Programming	travelling_salesman.py
🚀 Quick Start Guide
Prerequisites
Python 3.8+ installed on your system.
Running Practical Scripts
Navigate to any practical directory and execute the target Python file using your terminal:

# Practical 1: Sorting
cd practical_1 && python bubblesort.py

# Practical 2: Searching
cd practical_2 && python binary_search.py

# Practical 3: Max Heap
cd practical_3 && python max_heap.py

# Practical 4: Factorial
cd practical_4 && python factorial.py

# Practical 5: 0/1 Knapsack
cd practical_5 && python knapsack.py

# Practical 6: Matrix Chain Multiplication
cd practical_6 && python matrix_chain_multiplication.py

# Practical 7: Coin Change
cd practical_7 && python coin_change.py

# Practical 8: Graph Traversal
cd practical_8 && python graph_traversal.py

# Practical 9: Prim's MST
cd practical_9 && python prims_algorithm.py

# Practical 10: Kruskal's MST
cd practical_10 && python kruskals_algorithm.py

# Practical 11: Floyd-Warshall
cd practical_11 && python floyd_warshall.py

# Practical 12: Travelling Salesman Problem
cd practical_12 && python travelling_salesman.py
⚡ Key Insights & Empirical Findings
Sorting Performance:
Divide-and-Conquer algorithms ($\mathcal{O}(n \log n)$) like Merge Sort and Quick Sort scale significantly better than quadratic algorithms ($\mathcal{O}(n^2)$) as input size 
n
 grows larger.
Search Optimization:
Binary Search outperforms Linear Search exponentially on large datasets, reducing search steps from 
n
 to 
log
2
⁡
(
n
)
.
Heap Structure Efficiency:
Building a heap takes linear time 
O
(
n
)
, allowing fast construction of Priority Queues with 
O
(
log
⁡
n
)
 logarithmic insertion and deletion costs.
Recursion vs. Iteration Trade-offs:
Both iterative and recursive factorial achieve 
O
(
n
)
 time complexity, but the iterative version is strictly more space-efficient (
O
(
1
)
 auxiliary space) by eliminating call stack overhead.
0/1 Knapsack Optimization:
Dynamic Programming solves the 0/1 Knapsack problem in pseudo-polynomial time 
O
(
n
×
W
)
, guaranteeing an optimal subset selection where item values are maximized without exceeding capacity 
W
.
Matrix Chain Multiplication:
Dynamic Programming reduces matrix parenthesization complexity from Catalan time 
Ω
(
4
n
/
n
3
/
2
)
 to polynomial time 
O
(
n
3
)
.
Greedy vs. Dynamic Programming Trade-offs:
For Coin Change, Greedy Choice is fast ($\mathcal{O}(n \log n)$) but fails to guarantee global optimality on arbitrary coin denominations. Dynamic Programming guarantees an optimal minimum coin solution ($\mathcal{O}(n \times \text{amount})$).
Graph Traversal Paradigms:
DFS uses stack frames for deep path-finding and cycle detection. BFS uses a FIFO queue for level-order exploration and shortest paths in unweighted graphs. Both run in linear time 
O
(
V
+
E
)
.
Minimum Spanning Trees (Prim vs. Kruskal):
Prim's Algorithm ($\mathcal{O}(E \log V)$) grows trees from vertices, excelling on dense graphs (
E
≈
V
2
). Kruskal's Algorithm ($\mathcal{O}(E \log E)$) processes global edges using Disjoint Set Union (DSU), excelling on sparse graphs (
E
≪
V
2
).
All-Pairs Shortest Paths:
Floyd-Warshall computes shortest paths between all pairs of nodes in 
O
(
V
3
)
 time, outperforming repeated single-source shortest path execution on dense graphs.
Exact NP-Hard Problem Optimization (TSP):
Held-Karp DP with Bitmasking optimizes TSP from factorial time 
O
(
N
!
)
 to exponential time 
O
(
N
2
⋅
2
N
)
, making exact solutions feasible for larger problem sizes.

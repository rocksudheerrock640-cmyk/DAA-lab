# DAA-lab
# Practical 1: Sorting Algorithms
This practical implements Selection Sort, Bubble Sort, and Merge Sort, insertion sort, quick sort Each algorithm includes implementation, time complexity analysis (best, worst, and average cases), and execution time measurement.

# Practical 2: Linear Search
This practical implements the Linear Search algorithm with interactive user input. It demonstrates:

Implementation of linear search that returns the index of the target (or -1 if not found).
Measurement of execution time using time.perf_counter().
Time complexity analysis (Best, Average, Worst cases).
Usage:

Interactive: run the script and follow prompts to provide the list and target value.
Demo: run the script with a demo flag (if provided in the script).
linear search
binary search
# Practical 3: Max-Heap and Min-Heap Sort
Aim

To implement Min-Heap and Max-Heap Sort in Python.

Description Min-Heap Sort: Sorts elements in ascending order. Max-Heap Sort: Sorts elements in descending order. Execution time is measured using time.perf_counter(). Time Complexity Best Case: O(n log n) Average Case: O(n log n) Worst Case: O(n log n) Conclusion

Min-Heap and Max-Heap Sort were successfully implemented to sort elements in ascending and descending order respectively.

# Practical-4:Factorial of ieterative and recursive function
In this practical, we learned how to find the factorial of a number using two different methods: iterative and recursive. In the iterative method, we use a loop to multiply the numbers from 1 to the given number. In the recursive method, the function calls itself with a smaller value until it reaches the base condition. Both methods give the same factorial result, but they work in different ways.

CONCLUSION:

From this practical, we understood the difference between iterative and recursive approaches for solving a problem. Both methods are useful for calculating factorials, and this practical helped us understand how loops and recursion can be used to solve the same problem. CONCLUSION:

From this practical, we understood the difference between iterative and recursive approaches for solving a problem. Both methods are useful for calculating factorials, and this practical helped us understand how loops and recursion can be used to solve the same problem.

# practical-5: Knapsack Problem
This project is a Python program that solves the 0/1 Knapsack Problem using Dynamic Programming. The program takes the number of items, their weights, values, and the maximum capacity of the knapsack as input. It then finds the maximum value that can be carried without exceeding the given capacity. The program also displays the selected items and the execution time. This project is simple and useful for understanding the basic concept of Dynamic Programming in Python.

How to Run

To run the program, make sure Python 3 is installed on your computer. Save the code in a file named knapsack.py and run it using the command python knapsack.py in the terminal.

Example

For 4 items with weights 2, 3, 4, 5 and values 3, 4, 5, 6, with a knapsack capacity of 5, the maximum value is 7 and items 1 and 2 are selected.

Conclusion

This project demonstrates how Dynamic Programming can be used to solve the 0/1 Knapsack Problem. It helps in finding the best combination of items while keeping the total weight within the given capacity. The project is simple and helpful for learning Python and Dynamic Programming.

# PRACTICAL-6 MATRIX CHAIN MULTIPLICATION
Matrix Chain Multiplication is a Dynamic Programming problem that finds the most efficient way to multiply a sequence of matrices.

The main objective is to determine the optimal order of matrix multiplication that minimizes the total number of scalar multiplications. The order of the matrices remains unchanged; only the placement of parentheses is optimized.

This project implements the Matrix Chain Multiplication algorithm using Python and Dynamic Programming.

# PRACTICAL 7:Coin Change Problem Using Dynamic Programming
This project provides a Python solution to the Coin Change Problem using Dynamic Programming. The program determines the minimum number of coins required to make a given target amount from a set of available coin denominations.

The algorithm builds a dynamic programming table to store the minimum coins needed for every amount from 0 to the target value. By reusing previously computed results, it efficiently finds the optimal solution and avoids redundant calculations.

# PRACT8-(DAA)
SUMMARY :

Graph traversal is an important technique used to visit all the vertices of a graph systematically. DFS explores a graph deeply by visiting a vertex and then recursively visiting its unvisited neighbors. BFS explores the graph level by level using a queue data structure. Both DFS and BFS have a time complexity of O(V + E), where V is the number of vertices and E is the number of edges. These searching techniques are widely used in path finding, network analysis, and many other computer science applications.

CONCLUSION :

The graph traversal program successfully implements both DFS and BFS searching techniques using Python. DFS uses a depth-based approach, while BFS visits vertices level by level. Both methods efficiently traverse the vertices and edges of a graph. The program accepts user input, making it flexible for different graph structures and starting vertices. Thus, DFS and BFS are useful and fundamental techniques for solving various graph-based problems.

If the target amount can be formed, the program returns the minimum number of coins required. Otherwise, it returns -1 to indicate that no valid combination exists.

Features Efficient Dynamic Programming approach Finds the minimum number of coins required Handles impossible cases by returning -1 Simple and easy-to-understand Python implementation Complexity Time Complexity: O(n × amount) Space Complexity: O(amount) This project is useful for learning Dynamic Programming concepts, practicing algorithm design, and preparing for coding interviews.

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

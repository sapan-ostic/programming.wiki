Topological Sort is mainly used with Directed Acyclic Graphs (DAG) where nodes have dependencies. 

Methods to sort DAG:
1. 1. Find the level-order-set of the graph.
   2. Append the nodes with level set 0 in the queue.
   3. While queue is not empty
      1. visit neighbors of current node
      2. reduce the level set value of neighbors
      3. if level set value of neighbors == 0 then append in queue.     

### How to identify cycle in the graph?

### Important LeetCode Problems:
1. [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/)

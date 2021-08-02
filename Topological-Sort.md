Topological Sort is mainly used with Directed Acyclic Graphs (DAG) where nodes have dependencies. 

Methods to sort DAG:
1. In-Degree 
   1. Find the indegree of the graph.
   2. Append the nodes with indegree 0 in the queue and also to the result list.
   3. While queue is not empty
      1. visit neighbors of current node
      2. reduce the indegree of neighbors by 1
      3. if indegree of neighbors == 0 then append in queue and also to the result list.

### How to identify cycle in the graph?

### Important LeetCode Problems:
1. [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/)

Topological Sort is mainly used with Directed Acyclic Graphs (DAG) where nodes have dependencies. 

## Methods to sort DAG:
### 1. In-Degree 
   * Find the indegree of the graph.
   * Append the nodes with indegree 0 in the queue and also to the result list.
   * While queue is not empty
      * visit neighbors of current node
      * reduce the indegree of neighbors by 1
      * if indegree of neighbors == 0 then append in queue and also to the result list.

   **How to identify cycle in the graph?**
   Here, we check the size of the result list. If size(result) < numNodes then its a cyclic graph.

### 2. DFS
   * Given a graph G
   * create visited initialized with false.
   * create a stack to store sequence of visited nodes
   * for all nodes in graph g
      * if (node is not visited) then run dfs(currentNode, g, visited, stack)
      
   * dfs(currentNode, g, visited, stack)
      * for all neigh of currentNode, 
        * if currentNode is visited continue else visited[currentNode] = true, stack.push(currentNode)
        * dfs(neigh, g, visited, stack)
   * return stack

   **How to identify cycle in the graph?**

### Important LeetCode Problems and References:
1. [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/)
2. [DFS Video](https://www.youtube.com/watch?v=n_yl2a6n7nM)
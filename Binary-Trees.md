### Structure of Binary Tree
Binary Tree is a tree structure with only two children (branches).
```C++
/**
       Head 
       /  \
    left  right
**/

class Node{
private: 
    Node(double data_)

   ~Node{ // destructor
       delete this;
    } 

public: 
   double data;
   Node* leftNode;
   Node* rightNode;
}
```

### Traversal
1. Pre-Order Traversal
```
Root -> LeftNode -> RightNode
```
```C++
void PreOrder(Node* root){
   

}
```

2. In-Order Traversal
```
LeftNode -> Root -> RightNode
```

3. Post-Order Traversal
```
LeftNode -> RightNode -> Root
```


### References:
1. [LeetCode](https://leetcode.com/explore/learn/card/data-structure-tree/134/traverse-a-tree/992/)





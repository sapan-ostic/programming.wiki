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
```C++
// Root -> LeftNode -> RightNode
void PreOrder(Node* root, vector<int>& list){
    if(!node){
        return;
    }    
    list.push_back(node->val);
    if (node->left){
        PreOrder(node->left, list);
    }
    if (node->right){
        PreOrder(node->right, list);
    }    
}
```

2. In-Order Traversal
```C++
// LeftNode -> Root -> RightNode
```

3. Post-Order Traversal
```C++
LeftNode -> RightNode -> Root
```


### References:
1. [LeetCode](https://leetcode.com/explore/learn/card/data-structure-tree/134/traverse-a-tree/992/)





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
void PreOrder(Node* node, vector<int>& list){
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

2. Post-Order Traversal
```C++
// LeftNode -> RightNode -> Root
    vector<int> inorderTraversal(TreeNode* root) {
        vector<int> list;
        if (!root){
            return list;
        }
        stack<TreeNode*> openlist;
        TreeNode* current = root;
        while(!openlist.empty() || current){
            while(current){
                openlist.push(current);
                current = current->left;
            }
            current = openlist.top();
            openlist.pop();
            list.push_back(current->val);
            current = current->right;
        }
        return list;
    }
```

3. In-Order Traversal
```C++
// LeftNode -> Root -> RightNode
```


### References:
1. [LeetCode](https://leetcode.com/explore/learn/card/data-structure-tree/134/traverse-a-tree/992/)





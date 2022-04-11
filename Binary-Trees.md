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
```C++
/**
 * Traversals in Binary Tree
 *                1
 *              /   \
 *             2     3
 *            / \   / \
 *           4   N N   5
 * 
 * 1. Levelwise Travsersal [1, 2, 3, 4, N, N, 5]
 * 2. In-order Travsersal (Left, Root, Right)[4, 2, N, 1, N, 3, 5]
 * 3. Pre-order Travsersal (Root, Left, Right)[1, 2, 4, N, 3, N, 5]
 * 4. Post-order Travsersal (Left, Right, Root)[4, N, 2, N, 5, 3, 1]
 */
```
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
```

3. In-Order Traversal
```C++
// LeftNode -> Root -> RightNode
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


### References:
1. [LeetCode](https://leetcode.com/explore/learn/card/data-structure-tree/134/traverse-a-tree/992/)





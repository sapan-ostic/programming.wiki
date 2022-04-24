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
    Node(int data_)

   ~Node{ // destructor
       delete this;
    } 

public: 
   int data_;
   Node* left_node_;
   Node* right_node_;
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
1. Level Order traversal
```C++
void LevelOrderTraversal(Node* root){
   if (!root) {
      return;
   }
   std::queue<Node*> list;
   list.push(root);
   while (!list.empty()){
      Node* current = list.front();
      list.pop();

      if(current->left_node_){
         // Do something on left node
         std::cout << " L: " << current->left_node_->data;
         list.push(current->left_node_);
      }
      if(current->right_node_){
         // Do something on right node
         std::cout << " R: " << current->right_node_->data;
         list.push(current->right_node_);
      }
   }
}
```
2. In-order Traversal
```C++
```
2. Pre-Order Traversal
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
std::vector<TreeNode*> postorderTraversal(TreeNode* root) {
    vector<TreeNode*> postOrder;
    if (root == NULL)
        return postOrder;
    stack<TreeNode*> stack;
    stack.push(root);
    while(!stack.empty()) {
        TreeNode* curr = stack.top();
        stack.pop();
        postOrder.insert(postOrder.begin(), curr);
        if (curr->left != NULL)
            stack.push(curr->left);
        if (curr->right != NULL)
            stack.push(curr->right);
    }
    return postOrder;
}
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





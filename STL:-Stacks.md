### Stacks

### Pros and Cons
1. Arrays
     1. cannot change size
     2. Access: O(1)
     3. Movement: Forward and Backward 
     4. Insertion: O(n), shifting might be required
     5. Deletion: O(n), shifting is required

2. Singly Linked List
     1. Size can be changed
     2. Access: O(n)
     3. Movement: Forward or Backward
     4. Insertion: O(n), no shifting
     5. Deletion: O(n), no shifting

3. Stack: LIFO (Last In First Out)
     1. Size can be changed
     2. Access: O(1)
     3. Movement: one direction
     4. Insertion: O(1)
     5. Deletion: O(1)

### Stack Operations
1. `empty()`: Test whether container is empty
2. `size()`: Return size
3. `top()` : Access next element
4. `push()`: Insert element
5. `emplace()`: Construct and insert element
6. `pop()`: Remove top element
7. `swap()`: swap contents

### Construction
```C++
    std::deque<int> mydeque (3,100);          // deque with 3 elements
    std::vector<int> myvector (2,200);        // vector with 2 elements

    std::stack<int> first;                    // empty stack
    std::stack<int> second (mydeque);         // stack initialized to copy of deque

    std::stack<int,std::vector<int> > third;  // empty stack using vector
    std::stack<int,std::vector<int> > fourth (myvector);
``` 

   

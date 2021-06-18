### Back to Basics

1. Pointer objects hold address of the another object. 
2. A pointer type include the type of object that the pointer is pointing to.
3. For object x `&x` returns the address of the object. 
4. We can update what the pointer is pointing to.
``` C++
int i, j;
int ptr* = &i;   // a pointer to int with address of i (1,2,3)
ptr = &j; // ptr points to address of j (4)
```


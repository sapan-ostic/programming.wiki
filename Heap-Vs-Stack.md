## Stack Memory 
1. Static Memory: once the memory is allocated it cannot be changed. 
2. Available for short term storage (scope).
```C++
int* ptr = nullptr;
int size = 2;
{
   int arr[size];
   ptr = arr;
   arr[0] = 1;
   arr[1] = 2;
}
for (int i {0}; i<size; ++i){
   printf("%d \n", ptr[i]);
}
```
3. small/limited (8 MB Linux typisch)
4. Memory allocation is fast
5. LIFO (Last in First Out) structure
6. Items added to top of the stack with push
7. Items added to top of the stack with pop 

## Heap Memory
1. Dynamic Memory
2. Available for long time (program runtime)
3. Raw modifications possible with new and delete. 
4. Allocation is slower than stack allocation.
5. Can be as large as RAM (8 GB, 16 GB ...)
6. Memory is not freed automatically.
```C++
int size = 2;
int* ptr = nullptr;
{
  ptr = new int[size];
  ptr[0] = 42;
  ptr[1] = 13;
} // End of Scope does not free heap memory!
// Correct access, variable still in memory
for(int i{0}; i<size; ++i){
   printf("&d", ptr[i]);
} 

delete[] ptr; // Free memory
```

### References:
1. [CPP-07 Modern C++: Pointers, const with pointers, Stack and Heap, Memory leaks (2018, Igor)] (https://www.youtube.com/watch?v=WxU5e2GKfqc)
2. [Static Vs Dynamic Memory Allocation](https://www.geeksforgeeks.org/difference-between-static-and-dynamic-memory-allocation-in-c/)
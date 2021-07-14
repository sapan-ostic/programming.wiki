### References:
1. [CppCon: Back to Basics](https://www.youtube.com/watch?v=xGDLkt-jBJ4)

### Issues with raw pointers 
 * Uninitialized pointers: Pointing anywhere in the memory
 * Memory Leaks: Lost the address/pointer to the allocated memory
 * Dangling Pointers: Pointers pointing to de-allocated memory
 * Not exception safe:

### Types of Pointers
1. `auto_ptr` (deprecated)
1. `unique_ptr`: C++11 replacement for `auto_ptr`, C++14 adds `make_unique`
1. `shared_ptr`: C++11, C++17 adds `shared_ptr<>`.
1. `weak_ptr`: C++11 

### Unique Pointers
1. Used for exclusive-ownership resource management. 
2. Definition:
```
std::unique_ptr<int> p1 = std::make_shared<int>(100); // preferred method
std::unique_ptr<int> p1 {new int {100}}; // non-preferred method
```
3. Simple Template
```C++
template<class T>
class unique_ptr{
   T* p_ = nullptr; 
   ~unique_ptr(){
      delete p_;
   }
};
```

### Shared Pointers
1. 

### Weak Pointers
1. 
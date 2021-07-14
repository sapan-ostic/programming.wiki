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
4. Unique Pointer is movable, more precisely _move-only_ meaning that the move constructor nulls out the source pointer.
5. Specialization for array types
```C++
template<class T>
class unique_ptr<T[]> {
   T* p_ = nullptr;
   ~unique_ptr(){
      delete [] p_;
   }
};
```


### Shared Pointers
1. 

### Weak Pointers
1. 

## Advanced Discussion
### 1. Unique Pointers
1. Custom Deleters
`unique_ptr` is always a templte of two parameters. The deleter is defaulted as `std::default_delete<T>` class.
```C++
template<class T, class Deleter = std::default_delete<T>>
class unique_ptr {
   T* p_ = nullptr;
   Deleter d_; // created an object to call deleter method

   ~unique_ptr(){
      if(p_) d_(p_);
   }
};

template<class T>
struct default_delete{
   void operator()(T* p) const { // operator () is overloaded
      delete p; 
   }
};
``` 

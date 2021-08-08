## Pointer

1. Pointer objects hold address of the another object. 
2. A pointer type include the type of object that the pointer is pointing to.
3. For object x `&x` returns the address of the object. 
4. We can update what the pointer is pointing to.
5. Pointer can point to nothing.
6. Use `*` to dereference the pointer to get the value of the object. 
``` C++
int i{10}, j{20};
int *ptr = &i;   // a pointer to int with address of i (1,2,3)
ptr = &j; // ptr points to address of j (4)
int *p = nullptr; // p doesn't point to anything (5) 
int m = *ptr; // m stores the value ptr points to (6)
```

### Pointer and Object lifetimes
1. Pointer and the object its pointing may have different lifetimes. As in below, the scope of `val` is limited to only the foo function.
```C++
void foo(int* s){
   int val = *s; // 10
   // address of s: 200
}
int data = 10;
int *p = &data; // 100
foo(p); 
```
Note: Here we pass a pointer which is nothing but a int. We are not passing the address of pointer. So, a copy of pointer is created. 

Conversely, in following case pointer exists but not the data. 
```C++
int* g(){
   int i = 0; // i begins 
   return &i; // address of i 
}             // scope of i ends here

int *p = g(); // address has garbage now
```

## Reference
1. A reference is an alias for an already existing variable. Once a reference is initialized to a variable, it cannot be changed to refer to another variable. Hence, a reference is similar to a const pointer.
2. Thus, when a variable is passed by reference, its alias is created on the same memory location and both the variable and its alias can be modified inside the function.
```C++
#define log(x) std::cout << x << std::endl;
void foo(int val){
   val++;
   log(&val); // 100
}

int a = 10;
int* p = &a; // 100
foo(a); // a = 21 
```

## Key Differences between a pointer and reference:
1. A pointer can be initialized to any value anytime after it is declared. A reference must be initialized when is declared.
```C++
int a = 5;
int b = 10;
int* p = &a;
p = &b;
int &ref= a; // cannot be changed now. 
```
2. A pointer can be assigned a NULL. Reference cannot be null.
3. A pointer can be changed to point to some other variable of same type but a reference cannot be.

## Passing by Reference Vs By Pointer
``` 


```



### Key References: 
1. [https://www.educative.io/edpresso/differences-between-pointers-and-references-in-cpp](https://www.educative.io/edpresso/differences-between-pointers-and-references-in-cpp)
2. [YT: What is the Difference Between a Pointer and a Reference C++](https://www.youtube.com/watch?v=sxHng1iufQE)
3. [The Cherno: References in C++](https://www.youtube.com/watch?v=IzoFn3dfsPA)
4. [When to pass parameters by value, reference, and pointer](http://www.cplusplus.com/articles/z6vU7k9E/)
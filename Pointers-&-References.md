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

### Const with pointers
1. Pointers can point to const variable. Note, `a` here is not a const by itself. But `ptr`cannot change the object its pointing to. Though it can point to some other object. 
```C++
int a = 10;
int b = 10;
const int* ptr = &a;
ptr = &b;
// *ptr = 30; // Error
```

2. Pointers can be const:
```C++
int a = 10;
int* const ptr = &a;
log(*ptr);

int b = 20; 
a = b;
log(*ptr);

// ptr = &b; // Error, ptr can only point to a
```

3. It can be both. Neither a can change nor ptr. 
```C++
const int* const ptr = &a; 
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
1. Pass by value when the function does not want to modify the parameter and the
value is easy to copy (ints, doubles, char, bool, etc... simple types. std::string,
std::vector, and all other STL containers are NOT simple types.)

2. Pass by const pointer when the value is expensive to copy AND the function does
not want to modify the value pointed to AND NULL is a valid, expected value that
the function handles.

3. Pass by non-const pointer when the value is expensive to copy AND the function
wants to modify the value pointed to AND NULL is a vlaid, expected value that the
function handles.

4. Pass by const reference when the value is expensive to copy AND the function does
not want to modify the value referred to AND NULL would not be a valid value if
a pointer was used instead.

5. Pass by non-cont reference when the value is expensive to copy AND the function wants
to modify the value referred to AND NULL would not be a valid value if a pointer was used
instead.

6. When writing template functions, there isn't a clear-cut answer because there are a few
tradeoffs to consider that are beyond the scope of this discussion, but suffice it to say that
most template functions take their parameters by value or (const) reference, however
because iterator syntax is similar to that of pointers (asterisk to "dereference"), any
template function that expects iterators as arguments will also by default accept pointers
as well (and not check for NULL since the NULL iterator concept has a different syntax).

### Key References: 
1. [https://www.educative.io/edpresso/differences-between-pointers-and-references-in-cpp](https://www.educative.io/edpresso/differences-between-pointers-and-references-in-cpp)
2. [YT: What is the Difference Between a Pointer and a Reference C++](https://www.youtube.com/watch?v=sxHng1iufQE)
3. [The Cherno: References in C++](https://www.youtube.com/watch?v=IzoFn3dfsPA)
4. [When to pass parameters by value, reference, and pointer](http://www.cplusplus.com/articles/z6vU7k9E/)
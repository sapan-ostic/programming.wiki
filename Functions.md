### Glossary:
1. [Prototyping](#1-Prototyping)
2. [Default-Parameters](#2-Default-Parameters)
3. [Function Overloading](#3-Function-Overloading)
4. [Pass array to the function](#4-Pass-array-to-the-function)
5. [Scope](#5-Scope)
6. [Function Pointers](#6-Function-Pointers)
7. [Optional Function Parameters](#7-Optional-Function-Parameters)

Some Notes: 
1. Use `return void` to terminate function while returning no value.
2. `auto` is a valid return type that instructs the compiler to infer the type from the return statement. 
   

<h3 id="Prototyping">1. Prototyping</h3>

``` c++
#include <iostream>
void say_hello(); // Function Prototype

int main(){
	say_hello();
	return 0;
}

// Function definition
void say_hello(){ 
	std::cout<< "Hello ";
}
```


<h3 id="Default-Parameters">2. Default Parameters</h3>
The default parameters must be defined in the prototype only.

```c++
# include <iostream>

// default parameters must be defined only in prototypes
void say_hello(int, int N = 2);

int main(){
    std::vector<int> numbers_list;
	
    // example 1: Print Hello multiple time default 2
    say_hello(0);
    return 0;
}

void say_hello(int temp, int N ){
    for(int i = 0; i < N; i++){
        std::cout<< "Hello" << std::endl; 
    }
}
```

### 3. Function Overloading
Functions can have same name but must have different signature. The function signature is different if:
1. Number of arguments are different
2. type of arguments are different
3. `const` pointer/reference are used against non-constant  

Note: Function overloading is resolved at compile-time (static polymorphism). The overloaded functions are identified by **Name Mangling** algorithm. Also, functions cannot be overloaded alone with return types. 

### 4. Pass array to the function
**By Value:**
```c++
Definition: void function(int arr[])
call: function(arr)
```

**By Reference:** 
```c++
Definition: void function(int *arr)
call: function(arr)
```

### 5. Scope
global variable: accessible everywhere.
local variable: accessible only within scope.
static variable: Holds its value in the scope  
```c++
int global_var = 10; 

int function(){
   cout << global_var << endl; // 10
   
   int local_var_1 = 10;
   int local_var_2 = 20;
   
   {
       cout << local_var_1 << endl; // 10
       
       local_var_2 = 25;
       cout << local_var_2 << endl; // 25
   }
   cout << local_var_2 << endl; // 20
   
   int static_var = 100; // holds its value in scope, not reinitialized
   static_var = 2*static_var; // 200 on first visit, 400 on second visit 
}
```
### 6. Function Pointers
1. Pointer that holds the address of the function.
2. Type is same as the signature of the function (return type & arguments)
```C++
<ret> (*fnptr)(args) = &Function
int (*PtrAdd)(int, int) = &Add; // int Add(int, int)
```
3. Can be used indirectly to invoke the function even if the function name is not known.
4. Used by algorithms and classes for customization. 

### 7. Optional Function Parameters
**a. `constexpr`**: which indicates that the return value of the function is a constant value can be computed at compile time.
```C++
constexpr float Distance(Point2D a, Point2D b){
    return math::sqrt((a.x-b.x)^2 + (a.y-b.y)^2);
}
```
**Note**: As `Distance()` is computed during compile time, the arguments to the function must not be run-time dependent and must be fully defined during compile time. Like statements using for loops are executed at runtime. So, for-loops cannot be used in `constexpr` functions. 
 
**b. Linkage specifications `extern` or `static`**

**c. `inline`**, which instructs the compiler to replace every call to the function with the function code itself. Inlining can help performance in scenarios where a function executes quickly and is invoked repeatedly in a performance-critical section of code.
```C++
inline int Square(int x){
   return x*x;
}
```
Note: As inlines, replace the function call with the function body, the overhead in assigning arguments, function local variables, return variables are avoided. Also, inline functions are less prone to errors compared to Macros. 
```C++
#define Square(x) x*x
int a = 5;
Square(a + 1) // gives 5 + 1 * 5 + 1 = 11
``` 
<img src="https://user-images.githubusercontent.com/19823091/156749038-c4bd0cf1-761a-49bc-9a3b-d780a2d3c43f.png" width="500">

**d. `noexcept`**
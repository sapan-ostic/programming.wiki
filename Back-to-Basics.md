### Declarations Vs Definitions
1. Definitions are subset of Declarations. If a variable is defined it is also declared. 
```C++
int a; // declaration
void some_function(int a); // declaration

int a = 5; // definition
void some_function(int a){
   std::cout << "some function defined here" << std::endl;
} // definition
``` 

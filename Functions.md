# Functions

### 1. Prototyping

``` c++
# include<iostream>
void say_hello();

int main(){
	say_hello();
	return 0;
}

void say_hello(){
	std::cout<< "Hello ";
}
```

### 2. Default Parameters 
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
### 3. Pass array to the function
**By Value:** 
```c++
Definition: void function(int arr[])
use: function(arr)
```

**By Reference:** 
```c++
Definition: void function(int *arr)
use: function(arr)



### Generic Programming with Macros: Design logic behind STLs
Generic programming refers using same piece of code for other variable types. Following are methods to do generic programming:
1. **Macros**
2. **Function Templates**
3. **Class Templates**

### Macros (#define)
1. C++ preprocessor directives
2. No Type information
3. Simple substitution
```C++
#define MAX_SIZE 100
#define PI 3.14159
```
The preprocessor will first remove the `#define` statements from the code and then substitute any defined names with the values defined earlier. 

**Function:**
```C++
// We need following max function for every data type
int max(int a, int b){
   return (a > b) ? a : b; // conditional operator
}
std::cout << max(10, 5) << std::endl; // 10
```
**Macros:**
```C++
#define MAX(a,b) ((a > b) ? a : b)
std::cout << MAX(10, 5) << std::endl; // 10
std::cout << MAX(2.4, 6.7) << std::endl; // 6.7
std::cout << MAX('A', 'C') << std::endl; // C
```

### Problem with Macros
```
#define SQUARE(a) a*a
result = SQUARE(5); // 25
result = 5*5; // 25

result = 100/SQUARE(5); // Expect 4 but got 25 due to direct substitution 
result = 100/5*5; // 25 
```
Solution is using proper brackets. Hence, we must be very careful when using macros.
```C++
#define SQUARE(a) (a*a)
```
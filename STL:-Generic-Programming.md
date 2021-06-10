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
Mostly used with C. Compatible with C++.
```C++
#define MAX(a,b) ((a > b) ? a : b)
std::cout << MAX(10, 5) << std::endl; // 10
std::cout << MAX(2.4, 6.7) << std::endl; // 6.7
std::cout << MAX('A', 'C') << std::endl; // C
```

### Problem with Macros
```C++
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

### Function Templates
Here instead of preprocessor, compiler generates the appropriate function/class from the blueprint as required. Note that the function/class is not created from their templates if they have not been called/used. 
**Max function**
```
template<typename T>
T max(T a, T b){
   return (a > b) ? a : b;
}
std::cout << max(5.5, 2.3) << std::endl; // 5.5, type identified automatically
std::cout << max<int>(5.5, 2.3) << std::endl; // 5, type set by user
```
**Note:** Our template works as long as the `>` operator is supported by the data. For classes operator must be overloaded for the max template to be used with class objects. 

**Multiple template parameters**
```C++
template <typename T1, typename T2>
void some_function(T1 a, T2 b){
   std::cout << a << " " << b << std::endl;
}

some_function(3, 'C');
```

### Operator overloading for Struct/Classes
```C++
struct Person{
   std::string name;
   int age;
   // Operator Overloading
   bool operator>(const Person& rhs) const{
      return this->age>rhs.age;
   }
}
```

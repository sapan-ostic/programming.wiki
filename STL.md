STL provides standard library for most useful entities in c++. The main components are:
1. **Containers**: vector, stacks, queues, ...
2. **Algorithms**: sort, reverse, accumulate ... 
3. **Iterators**: access elements inside containers

### Types of containers: 
1. **Sequence containers**: array, vector, list, forward_list, deque
2. **Associative containers**: set, multi set, map, multi map
3. **Container Adapters**: stack, queue, priority queue

Note: Adapters dont support the STL algorithms

### Types of Iterators:
1. **Input Iterator**: from the container to the program
2. **Output Iterator**: from the program to the container
3. **Forward Iterator**: navigate one item at a time in one direction
4. **Bi-directional iterators**: navigate one item at a time both directions
5. **Random Access iterators**: directly access a container item 

### Algorithms
There are around 60 algorithms in two categories:
1. **Modifying**: algorithms that modify containers. E.g. sort
2. **Non-Modifying**: algorithms that don't modify containers. E.g. accumulate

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

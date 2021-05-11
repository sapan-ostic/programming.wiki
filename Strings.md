# Strings
Reference: [const char* | char[ ] | std::string ](https://www.geeksforgeeks.org/char-vs-stdstring-vs-char-c/)

### Using C-style strings
1. Sequence of char
2. Terminated by Null char
3. constant
4. Library: `#include <cctype> // contains functions isalpha(c), isalnum(c), isdigit(c), tolower(c), toupper(c) ...` 
5. Definition
   1. Using C literals
   ``` c
   const char* str = "Hello World"; // RHS is a C-string literals, const arrays of char and cannot be modified  
   cout << str << endl;  // Hello World 
   cout << str[0] << endl;  // H
   ```
   
   2. Using char arrays
   ```C
   char str[] {"Paris"}; // modifiable 
   // str[0] = "p"; // Error: as RHS is const char* and LHS is char
   const char* tmp = "p"; 
   str[0] = tmp[0]; // size of tmp is 2: [p, /0]
   cout << str << endl; //paris  
   ``` 

### String definitions:
``` c++
// std::string creates object from basic_string class.
// Do not include cstring or string.h as it implements const char* types.
// Best definition
std::string str = "Hello World";
cout << str << endl;  // Hello World 
```

``` c++
// Allows modification
char str[] = "Hello World";
cout << str << endl;  // Hello World 
```
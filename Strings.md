# Strings

### Definitions
1. Using C-style strings
   1. Sequence of char
   2. Terminated by Null char
   3. constant
   4. To use `#include <cctype> // contains functions isalpha(c), isalnum(c), isdigit(c), tolower(c), toupper(c) ...` 
   5. Definition
      ``` c
      const char* str = "Hello World"; // C-string literals are const arrays of char, cannot be modified  
      cout << str << endl;  // Hello World 
      cout << str[0] << endl;  // H
      ```

Reference: [char* | std::string | char[ ]   ](https://www.geeksforgeeks.org/char-vs-stdstring-vs-char-c/)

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
References: 
* [const char* | char[ ] | std::string ](https://www.geeksforgeeks.org/char-vs-stdstring-vs-char-c/)
* [Strings to Number](https://www.geeksforgeeks.org/converting-strings-numbers-cc/)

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
   str[0] = 'p';
   cout << str << endl; //paris  
   ``` 
6. Operations: Many operations can be performed on C-style strings using 
   ``` C++  
   #include <cstring>
   char[80] str; // uninitialized string`
   ```
   1. Copy: `strcpy(str, "Hello "); // Hello `
   2. Length: `strlen(str); // 6`
   3. Concatenate: `strcat(str, "there"); // Hello there`  
   4. Compare: `strcmp(str, "Another"); // -1`
   5. Search: 
7. Convert to numbers: `atoi` works only for C-Style strings. `stoi` (C++11) works for both c-style and `std::strings`. 
   ```C++
   # include <cstdlib>
   char str[20] {"10.5"};
   cout << atof(str) << endl; // 10.5
   cout << atoi(str) << endl; // 10   
   ```   

### String definitions:
``` c++
// std::string creates object from basic_string class.
// Do not include cstring or string.h as it implements const char* types.
// Best definition
std::string str = "Hello World";
cout << str << endl;  // Hello World 
```
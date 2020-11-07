# Strings
Reference: [char* | std::string | char[ ]   ](https://www.geeksforgeeks.org/char-vs-stdstring-vs-char-c/)

### String definitions:
``` c++
// pointer str points to const string literal. 
// No need to declare size. 
const char* str = "Hello World"; // C-string literals are const arrays of char, cannot be modified  
cout << str << endl;  // Hello World 
```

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
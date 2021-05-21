### String definitions:
* std::string is class in STL
* #include<string>
* contiguous in memory
* dynamic size
* work with input and output streams
* `==, <,>, ...` operators can be used
* can be converted to C style strings

### Declaration and Initialization
```C++
#include<string>
using namespace std;

string s1; // Empty
string s2 {"Paneer"}; // Paneer
string s3 {s2}; // Paneer
string s4 {"Paneer", 3}; // Pan
string s5 {s3, 0, 2}; // Pa
string s6(3, 'X'); // XXX
```

### Concatenations
```C++
string fname {"George"};
string lname {"Washington"};
string name;
name = fname + lname;
cout << name << endl; // George Washington
name = "George" + "Washington" // Illegal
```
Note: `+` operator doesn't work with C-style strings. 

### Useful functions
1. Substring: `string.substr(start, length)`
2. Find: `string.find(search_string)` , return the starting index of the substring.
```C++ 
sting s1 {"This is a test"};
cout << s1.find("This"); // 0
cout << s1.find("is"); // 2 
```
 
``` c++
// std::string creates object from basic_string class.
// Do not include cstring or string.h as it implements const char* types.
// Best definition
std::string str = "Hello World";
cout << str << endl;  // Hello World 
```
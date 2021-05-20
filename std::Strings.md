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
``` c++
// std::string creates object from basic_string class.
// Do not include cstring or string.h as it implements const char* types.
// Best definition
std::string str = "Hello World";
cout << str << endl;  // Hello World 
```
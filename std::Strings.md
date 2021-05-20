### String definitions:
* std::string is class in STL
* #include<string>
* contiguous in memory
* dynamic size
* work with input and output streams
* `==, <,>, ...` operators can be used
* can be converted to C style strings

``` c++
// std::string creates object from basic_string class.
// Do not include cstring or string.h as it implements const char* types.
// Best definition
std::string str = "Hello World";
cout << str << endl;  // Hello World 
```
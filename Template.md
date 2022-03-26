Template creates block of code replacing the template variable with the used datatype/class during the compilation based on the usage. 

Example: 
```C++
template <typename T>
T minimum(const T& lhs, const T& rhs)
{
    return lhs < rhs ? lhs : rhs;
}

minimum(4,5); // int
minimum(4.5, 5.0); // double
minimum<int>(4.5, 8.0); // int
```
Here, the function takes in the input of type T which is deduced during the compile time as specified by the user. As shown in example, T takes the type int. Hence, the all the arguments and return variables take type int in the above example.

`T` is the template parameter, the **`typename`** keyword says that this parameter is a placeholder for the type. When the function is called, the compiler will replace every instance of `T` with the concrete type argument that is either specified by the user or deduced by the compiler, process known as *template argument deduction*. After which the compiler generates a class or function from a template through process known as *template instantiation*; `minimum<int>` is an instantiation of the template `minimum<T>`.

Argument deduction can overwritten by specifying the type as shown above.

**Explicit Instantiation: ** User explicitly 

### Definition 
```C++
#include<iostream>
#include<string>
using namespace std::cout;
using namespace std::string;
using namespace std::endl;

template<typename T>
void Print(T value){
   cout << value <<endl;
}

void AddOne(T value){
   cout << valu+1 <<endl;
}

int main(){
  Print(5); //5
  Print<int>(5); // explicitly define int input
  Print(5.5f); // 5.5 
  Print("WPI"); //WPI 
  return 0;
}

```

### Notes:
1. The template is created only when it is called. E.g. AddOne has error but the code compiles fine as the template isn't actually created as it is never used. This depends on the compiler, Clang might give an error.
2. Templates are fragile and difficult to debug. We dont know what code is the compiler creating. Its recommended to use templates for logging purpose. 

### Template for a class
```C++
template<typename T, int N>
class Array{
   private:
       T array[N];
   public:
       int getSize() const {return N;}
};

int main(){
   Array<string, 5> a; // An array of string of 
   cout << a.getSize() << endl; // 5
}
```
Here we use template to create a array of size N. Very useful when we want to define an array during the runtime.


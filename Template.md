Template creates block of code replacing the template variable with the used datatype/class during the compilation based on the usage. 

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

### Template for a class
```C++
template<int N>
class Array{
   private:
       int array[N];
   public:
       int getSize() const {return 5;}
};

int main(){
   Array<5> a;
   cout << a.getSize() << endl; // 5
}
```
Here we use template to create a array of size N. Very useful when we want to define an array during the runtime.  
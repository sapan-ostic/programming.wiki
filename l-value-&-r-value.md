## l-value & r-value

```C++
int i = 10;
```
l-value is something that takes memory while r-value is something that is temporary.
Here, `i` is an l-value. And `10` is an r-value. Another example is 
```C++
int GetValue(){ return 10;}

int main(){
   int i = GetValue();
   GetValue() = 5; // Error: expression must be a modifiable l-value
}
```
Here, `i` & `a` are l-values and function `GetValue()` returns a r-value. 

## l-value reference & r-value reference
```C++
// Returns a l-value reference.
int& GetValue(){ 
   static int value = 10;
   return value;
}

int main(){
   int i = GetValue();
   GetValue() = 5; // valid expression 
}
```
## Notes:
1. We cannot have an l-value reference of an r-value. L-value reference can be taken only from l-value. 
```C++
void SetValue(int value){

}

// Expecting a reference
void SetValueUsingReference(int& value){

}

int main(){
   int i = 10;
   SetValue(i);  // l-value
   SetValue(10); // r-value
   SetValueUsingReference(10); // Error: initial value to a non-const must be an lvalue
}
```
2. Const l-value references can have r-values. 
```C++
int& i = 10;       // Error: l-value reference can have only lvalues
const int& j = 10; // Valid
```
So a way to pass both values to a function is by passing a const reference to the function.
```C++
void SetValue(const int& value){}

int main(){
   int i = 10;
   SetValue(i);
   SetValue(10);
}
```
3. Example with string
```C++
void PrintName(std::string& name){
   std::cout << name << std::endl;
}

int main(){
   std::string firstName = "Sapan";
   std::string lastName = "Agrawal";
   std::string fullName = firstName + lastName; // rhs is r-value, as it is evaluated and stored temporarily

   PrintName(fullName); // Valid
   PrintName(firstName + lastName); // invalid, so better use const ref in the function input
}
```
4. R-value reference
We can strictly enforce a function to take an rvalue by using `&&` symbol.
```C++
void SetValue(int&& value){}

int main(){
    int i = 10;
    SetValue(i); // Error: an rvalue reference cannot be bound to an lvalue
    SetValue(10);
}
```
5. If functions are overloaded, r-value reference is chosen over function accepting both values.
```C++
PrintName(std::string& name){std::cout << "[lvalue ]" << name <<std::endl;}
PrintName(std::string&& name){std::cout << "[rvalue ]" << name <<std::endl;}
PrintName(const std::string& name){std::cout << "[value ]" << name <<std::endl;}

void main(){
   std::string name = "Sapan";
   PrintName(name);    // 
   Print("Sapan");

}
```

### Summary:
1. l-value has name. r-value does not have a name.
2. 
1. Pass by lvalue only: ```void SetValue(int& value)```
2. Pass by rvalue only: ```void SetValue(int&& value)```
3. Pass by both value:  ```void SetValue(const int& value)```
4. If functions are overloaded, r-value & l-value reference functions are chosen over function accepting both values.   

### Reference
1. [The Cherno](https://www.youtube.com/watch?v=fbYknr-HPYE)



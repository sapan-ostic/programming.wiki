### Inheritance Vs Composition
1. Inheritance: "is-a", Composition: "has-a"
   1. Employee 'is-a' Person 
   2. Savings Account 'is-a' Account
   3. Employee 'has-a' salary
   4. Person 'has-a' account 
 
### Composition Example
```C++
class Person{
private:
   std::string name; // has-a name
   Account account;  // has-a account  
};
```

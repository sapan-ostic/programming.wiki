Creates new classes from existing class but with additional features. Example, class Geometry is inherited by class Square, Circle, etc.

```C++
class Base{ //or parent, super class
   int p1;
   int p2;
   int p3;
}

// Inheritance
class Derived: access-specifier Base{ // child, sub class
   int d1;
   int d2;
}
```
Access specifiers can be: `public, private(default) or protected`

### Notes
1. Inheritance has "is-a relationship". i.e. **derived class _is a_ base class.**, circle is a shape, savings acct is an account.
   1. Public Inheritance
   2. Derived class object can be used wherever base class is used.
      ```C++
      Derived d1;
      std::vector<Derived> d_vect {d1};
      d_vect.push_back(Base b1);
      ```
2. Generalization reduces code, specialization adds unique features. 
3. Inheritance or Class Hierarchies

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

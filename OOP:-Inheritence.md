[OOPS Basics](https://github.com/sapan-ostic/programming/wiki/OOPS:-Basics) < [Home](https://github.com/sapan-ostic/programming/wiki) > [Polymorphism](https://github.com/sapan-ostic/programming/wiki/OOPS:-Polymorphism) 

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
3. Provide Inheritance or Class Hierarchies
4. Access Specifiers
   1. `public`: 'is-a' relationship 
5. Multiple Inheritance: New class is created from two or more classes (not explored here).

### Access methods
Base attributes are ...

1. Class
   1. public: accessible outside class
   2. protected: public in heritance, private otherwise
   3. private: accessible only within class
2. public inheritance
   1. public: accessible in/outside derived class
   2. protected: public in derived, private otherwise
   3. private: not accessible in derived class
3. protected inheritance
   1. public: accessible within the derived/hierarchical classes
   2. protected: accessible within the derived/hierarchical classes
   3. private: not accessible
4. private inheritance
   1. public: accessible only inside the derived class
   2. protected: accessible only inside the derived class
   3. private: not accessible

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

### Constructors and Destructors
1. Base class constructor is called before the Derived class constructor.
2. Derived Class can use the Base class information during the initialization. Hence, Base Class must be initialized first before the Derived Class.
```C++
Base base; // Base constructor called
Derived derived; // Base constructor called
                 // Derived constructor called
```
3. When deleting a Derived class object, Derived class destructor is called before the base class destructor.

### Questions:
1. How to intialize Base Class constructor from Derived class? 
2. How to invoke/use Base Class constructor, destructor and overloaded operators in derived class?

### Something very important to understand 
Always remember that Derived class is the Base Class. Thus following operation is totally valid. 
```C++
Base* basePtr = new Derived(); 
```
Here, we have created a Base pointer that points to Derived instance. Remember, at the end its a derived instance. 

Similarly we can, 
```C++
vector<Base> vect;
vect.push_back(Derived(1));
vect.push_back(Derived(2));
``` 
We can add Derived Class objects into the Base class vector as "Derived class is a Base class". Vice versa is not true. Thus, as we can collect add the different derived class object into single container due to the Base class abstraction. And with polymorphism we can still execute the individual behaviors. 

### Initialize Base class constructor from Derived Class Constructor
```C++
class Base{
public:
   Base();  // no-arg constructor
   Base(int);  // overloaded constructor
};

class Derived : public Base{
public:
Derived(); // no-arg constructor
Derived(int x): // overloaded constructor
     Base(x),
     double_val{x*2}{
}
};
``` 

### Copy Constructor and Destructor in Inheritance
```C++
class Derived : public Base{
   Derived(const Derived& source):
      Base(other),
      {derived class initializer list}{
}
};
```
For Destructor, consider the following example,
```C++
Base* bObj = new Derived();
delete bObj;
```
**Here, the Base Destructor is called but not the derived one. Hence if there are any raw pointers in the derived class, it results in memory leak.** To avoid this problem, we need to mark the Base Destructor as virtual. This updates the correct destructor in the vtable (something which tracks the corrected methods to be called in runtime/execution). This is basically the polymorphism.   

### Static Binding Vs Dynamic Binding
1. Static/Early: C++ decides which methods to be called at the compile time.
   Dynamic/Late: C++ decides which methods to be called at the runtime.
2. Static Binding is used by default.
3. Function calls are linked with definations during compile/run time respectively.
4. Static : function overloading
   Dynamic: virtual functions (as pointers are created in runtime)

### Multiple Inheritance
```C++
class Derived : public Base1, public Base2 {
}; 
```
[OOPS Basics](https://github.com/sapan-ostic/programming/wiki/OOPS:-Basics) < [Home](https://github.com/sapan-ostic/programming/wiki) > [Polymorphism](https://github.com/sapan-ostic/programming/wiki/OOPS:-Polymorphism)

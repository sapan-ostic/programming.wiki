### Why OOP?
1. Encapsulation: OOP binds Data and functions that manipulate that data together.
2. Information Hiding
3. Inheritance
4. Polymorphism

### Declaring Classes and Objects
```C++
Class Account{
   // private members
   double ssn; 

public:
   // attributes
   int balance;
   std::string name;
   
   // methods
   void print_balance(){
       std::cout << "balance: "<< balance << std::endl;
   }

   // method prototype
   void printName();
   void CheckSSN(double& ssn_);
};

Account::printName(){
    std::cout << "account holder name: " << name << std::endl;
}

Account::CheckSSN(double& ssn_){
   if(ssn_==ssn)
      std::cout << "identity verified" << std::endl;
   else
      std::cout << "identity not valid" << std::endl;
}

// Creating class object
Account sbi;

// on heap
Account *hdfc = new Account(); 
delete hdfc;
```

### Accessing members
1. dot operator: `object.member;`
2. `->` operator: `objptr->member` or `(*objptr).member` (dereferencing)
```C++
sbi.balance = 100;
hdfc->balance = 100;
(*hdfc).name = "Pradeep";
hdfc->print_balance(); // 100
```

### Access modifiers
1. public: accessible everywhere
2. private: only available to class **(default)**
3. protected: similar to private (more in inheritance)

### Header Files for Classes
To avoid duplicate include guards of class header files using:
```C++ 
#ifdef _ACCOUNT_H_
#define _ACCOUNT_H_

// Class Account

# endif // _ACCOUNT_H_
```
### Constructor and Destructor
1. Function overloading is possible
2. Constructors and destructors have no return.
3. By default, compiler builds empty constructor with attributes initialized randomly.
```C++
Account::Account(); // no args
Account::Account(double balance); // 1 args
```
4. In the following approach, the constructor first initializes attributes with random values and the assigns the user defined values.
```C++
Account::Account(){
   double balance = 100; // initialized with garbage and then assigned value
   std::string name = "sbi";
}
``` 

### Constructor Initialization list
```C++
Account::Account():
    balance{100},
    name{"hdfc"}
{
  // do something here 
}
```

### Constructor delegation
Use most versatile constructor to create other constructors.
```C++
Account::Account(double bal_val, std::string name_val):
    name{name_val},
    balance(bal_val){
}
Account::Account(double bal_val):
    Account{bal_val, ""}{
}
Account::Account(std::string name_val):
    Account{0, name_val}{
}
```

### Default parameters
Most simple method is to define constructor with default arguments.
```C++
Account::Account(std::string name="None", double balance=0);
```
**Note: Use default arguments in method prototype only.**


### Copy Constructors:
1. Copy of the object is made and done by C++ in-built copy-constructors:
   1. Passed by value
   ```C++
   diplay_account(Account a){
   // a is a copy of sbi
   // use p 
   // destructor for p here
   }
   Account sbi;
   display_account(sbi);
   ```
   2. Return
   ```C++
   Account create_fd_account(){
   Account fd(0, "FD");
   return fd;  // copy of fd is returned and destructed 
   }
   ```
2. User defined Copy constructor
```C++
Account::Account(const Account &source)
    :name{source.name},
     balance{source.balance}{
}
// OR using delegation
Account::Account(const Account &source)
    :Account{source.name, source.balance}{
}
```
3. For pointer data members, pointer will be copied and not the data it pointing to. 

### Shallow Vs Deep Copy
1. memberwise copy, each member data is copied from source
2. pointer is copied, not what it is 

**Shallow Copy**
```C++
class Shallow{
private:
   int *data; // raw pointer
public:
   Shallow(int d); // constructor
   Shallow(const Shallow &source); // copy constructor
   ~Shallow(); // destructor
}

Shallow::Shallow(int d){
   data = new int; // allocate storage
   *data = d; // assign value 
}

Shallow::Shallow(const Shallow &source):
   data{source.data}{
   std::cout << "Copy constructor-shallow is called" << std::end;
}

Shallow::~Shallow(){
   delete data; // clear heap memory
   std:: cout << "Destructor is called" << std::endl;
}
```
** Problem: both data and source.data point to the same area.**
Thus, when the second pointer is destroyed/goes out of scope, the data is lost upon calling the destructor. This happens because when the memory is cleared for the first pointer it is marked as free and has garbage value.

**Deep copy**
1. Copy the pointed-to-data.
2. Each pointer will have a unique storage in the heap
3. Use deep copy when you have raw pointers in the class data member.
```C++
class Deep{
private:
   int *data; // raw pointer
public: 
   Deep(int d); //constructor
   Deep(const Deep& source); // copy constructor
   ~Deep();
}
Deep::Deep(int d){
   data = new int{d};
}

Deep::Deep(const Deep& source){
   data = new int; 
   *data = *(source.data);
}

Deep::~Deep(){
   delete data;
}
```  
 
### Move Constructor
Moves data from the source to current object and nulls out the pointer at the source. 
```C++
class Move{
private:
   int *data; 
public:
   void set_data_value(int d){*data = d;}
   int get_data_value(){return *data;}
   Move(int d); // constructor
   Move(const Move &source); // copy constructor
   Move(Move &&source); //Move Constructor
   ~Move(); // Destructor
}

Move::Move(Move &&source):
   data{source.data}{
   source.data = nullptr; 
}
```
**Note: Move constructors will called for r-values not copy constructors**

### Inheritance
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


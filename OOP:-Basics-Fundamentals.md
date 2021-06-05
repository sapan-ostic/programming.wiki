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
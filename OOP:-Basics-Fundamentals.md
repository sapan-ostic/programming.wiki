### Why OOP?
1. Encapsulation: OOP binds Data and functions that manipulate that data together.
2. Information Hiding
3. Inheritance
4. Polymorphism

### Declaring Classes and Objects
```C++
Class Account{
   // attributes
   int balance;
   std::string name;
   
   // methods
   void print_balance(){
       std::cout << "balance: "<< balance << std::endl;
   }

   // method prototype
   void printName();
};

Class_Name::printName(){
    std::cout << "account holder name: " << name << std::endl;
}
```
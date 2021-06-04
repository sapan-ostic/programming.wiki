### Why OOP?
1. Encapsulation: OOP binds Data and functions that manipulate that data together.
2. Information Hiding
3. Inheritance
4. Polymorphism

### Declaring Classes and Objects
```C++
Class Class_Name{
   // attributes
   int a1;
   std::string s1;
   
   // methods
   void printHello(){
       std::cout << "Hello" << std::endl;
   }

   // method prototype
   void printWorld();
};

Class_Name::printWorld(){
    std::cout << "World" << std::endl;
}
```
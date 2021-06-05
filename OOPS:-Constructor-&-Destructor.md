Notes: 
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


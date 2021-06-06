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
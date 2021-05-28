Creates new classes from existing class but with additional features. Example, class Geometry is inherited by class Square, Circle, etc.

```C++
class Account{
   int balance;
   int deposit;
   int withdraw;
}

// Inheritence
class Saving_Acct:public Account{
   int interest rate;
}
```

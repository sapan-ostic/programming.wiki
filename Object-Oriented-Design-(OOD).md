[Plymorphism](https://github.com/sapan-ostic/programming/wiki/OOPS:-Polymorphism) < [Home](https://github.com/sapan-ostic/programming/wiki) >

### Types of Design Pattern:
1. Creational Design Pattern
2. Structural Design Pattern
3. Behavior Design Pattern

### 1. Creational Design Pattern
_Responsible for efficent object creation mechanisms which increase the flexibility and reuse of existing code_

**1. Factory Method (Virtual Constructor)**

Simply put its a method that creates an object. 
```C++
class Creator{
public: 
   virtual Product* create(ProductId);
};
Product* Creator::create(ProductId){
   Product* p{nullptr};
   if(ProductId==1)
      p = new Product1();
   if(ProductId==2)
      p = new Product2();
   return p;
};
```

2. Abstract Factory
3. Prototype
4. Builder + Director
5. Singleton


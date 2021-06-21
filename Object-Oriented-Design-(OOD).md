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
Product* factoryMethod(){
   Product p = new Product();
   p->aField = 1;
   p->someField = 2;
   p->someMethod();
   return p;
}
```


2. Abstract Factory
3. Prototype
4. Builder + Director
5. Singleton


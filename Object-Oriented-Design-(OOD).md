[Plymorphism](https://github.com/sapan-ostic/programming/wiki/OOPS:-Polymorphism) < [Home](https://github.com/sapan-ostic/programming/wiki) >

### Types of Design Pattern:
1. Creational Design Pattern
2. Structural Design Pattern
3. Behavior Design Pattern

### 1. Creational Design Pattern
_Responsible for efficent object creation mechanisms which increase the flexibility and reuse of existing code_

**1. Factory Method (Virtual Constructor)**
_Simply put its a method that creates an object._ 

```C++
class Product{
public:
   // some virtual operation for product
};

class ProductA : public Product{
public:
   // some override operation for product
};

class ProductB : public Product{
public:
   // some override operation for product
};

class Factory{
public: 
   virtual Product* createProduct(ProductId);
};

Product* Factory::createProduct(ProductId){
   Product* p{nullptr};
   if(ProductId==1)
      p = new ProductA();
   if(ProductId==2)
      p = new ProductB();
   return p;
}

// in main()
Factory* f = new Factory();
Product* p = f->createProduct(id);
// Do something with product
delete f, p;
```

### 2. Abstract Factory (Kit)
_Enables production of families of related objects without specifying their concrete classes._

Suppose here, we have multiple combination of products coming from multiple factories. We can abstract the products together and also the factory.
```xml

- client
  + getFactory(type)
  + Product = factory->buildProduct();
  + Product->show()

- abstractFactory
  Product;
    + getProduct1();
    + getProduct2();
    + buildProduct();

- FactoryA  // ChessFactory
  Product;   // Chess
    + getProduct1();  // ChessBoard
    + getProduct2();  // ChessPeices
    + buildProduct(); // Chess 

- FactoryB  // ScrabbleFactory
  Product;
    + getProduct1();  // ScrabbleBoard
    + getProduct2();  // ScrabblePieces
    + buildProduct(); // Scrabble

- abstractProduct; // Game
  Product1;  // Board  
  Product2;  // Pieces

- ProductA;  // Chess
  ProductA1; // ChessBoard
  ProductA2; // ChessPieces

- ProductB;  // Scrabble
  ProductB1; // ScrabbleBoard
  ProductB2; // ScrabblePieces
```

```C++
class Creator{
public:
   virtual Factory* createFactory(char ProductId){
       Factory* f{nullptr};
       if(ProductId=='A')
          f = new FactoryA(ProductId);
       if(ProductId=='B')
          f = new FactoryB(ProductId);
       return f;
   }
}

class FactoryA : public Factory{
public:
   // assume constructor implemented 

   virtual Product1* createProduct1() override {
      Product1* p1 {nullptr};
      if(ProductId=='A')
          p1 = new Product1();
          
   }

}
```


3. Prototype
4. Builder + Director
5. Singleton


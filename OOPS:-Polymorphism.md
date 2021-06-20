[Inheritance](https://github.com/sapan-ostic/programming/wiki/OOP:-Inheritence) < [Home](https://github.com/sapan-ostic/programming/wiki) > [OOD](https://github.com/sapan-ostic/programming/wiki/Object-Oriented-Design-(OOD))

Summary:
1. [What is Polymorphism?](#1-what-is-polymorphism)
2. [Using Base Class Pointers](#2-using-base-class-pointers)
3. [Static Vs Dynamic Binding](#3-static-vs-dynamic)
4. [Virtual Functions](#4-virtual-functions)
5. [Virtual Destructors](#5-virtual-destructors)
6. [Override and Final specifiers](#6-override-final)
7. [Using Base Class reference](#7-base-class-reference)
8. [Pure Virtual Function and Abstract Class](#8-virtual-funtion-abstract-class)
9. [Abstract Class as Interfaces](#9-interfaces)

<h3 id="1-what-is-polymorphusm">1. What is Polymorphism?</h3>
Polymorphism is ability of methods to exhibit different behaviors in inheritance.

Mainly two types:
1. Static/Compile time/Early Binding: Function overloading, operator overloading
2. Dynamic/Run time/Late Binding: function overriding

Motivation:
```C++
Base* basePtr = new Derived();
basePtr->display_class(); // display Base Class
```
Here, the `Base::display_class()` method is called instead of `Derived::display_class()` as we have a base class pointer.
We want to use derived class methods whenever Derived class instance is created. To do this, we define the base class function with `virtual` specifier.  
```C++
class Base{
public: 
   virtual void display_class();
};
```
Thus, polymorphism allows dynamic binding, where the program will check in runtime what the pointer is pointing to and correct method will be called.
 
<h3 id="2-using-base-class-pointers">2. Using Base Class Pointers</h3>
The Base Class pointer can come very handy when dealing with multiple derived classes. 

```C++
Derived1 d1 = new Derived1();
Derived2 d2 = new Derived2();
Derived3 d3 = new Derived3();
vector<Base*> vectEntity {d1, d2, d3};
for(int i{0}; i<vectEntity.size(); i++){
   vectEntity[i]->display_class();
}
delete d1, d2, d3;
```
Thus, we can collect all derived classes into single container due to the Base class abstraction. 

<h3 id="3-static-vs-dynamic">3. Static Vs Dynamic Binding</h3>
1. Static/Early: C++ decides which methods to be called at the compile time.
   Dynamic/Late: C++ decides which methods to be called at the runtime.
2. Static Binding is used by default.
3. Function calls are linked with definations during compile/run time respectively.
4. Static : function overloading
   Dynamic: virtual functions (as pointers are created in runtime)

<h3 id="4-virtual-functions">4. Virtual Functions</h3>
1. Redefined functions are statically bound.
2. Overridden functions are dynamically bound.

Syntax:
```C++
class Base{
public: 
   virtual void display_class();
};

class Derived : public Base{
public:
   virtual void display_class();
}
``` 

<h3 id="5-virtual-destructors">5. Virtual Destructors</h3>
Derived class objects defined by Base class pointers must be handled carefully.
```C++
Base* p = new Derived();
delete p;
```
Here if Base class destructor is not made virtual may result in memory leakage as derived class destructor is not called.
Thus use:

```C++
virtual ~Base();
```

<h3 id="6-override-final">6. Override and Final specifiers</h3>
Virtual functions must have same signature. But we might make a mistake and not overload the function in the derived class. To avoid such mistakes we use `override` specifier in the derived class. 
```
virtual void display_class() override {
}  
```

The final specifier is used to avoid further inheritance/polymorphism. 
The final specifier are used in two context:
1. Class level: prevents class from being derived from
2. method level: prevents virtual methods from overridden in derived class.

```C++
class SomeClass final{}; // cant be derived 

class Derived final : public Base {}; // No class can be derived from Derived Class
```
For methods:
```C++
class A{
virtual void do_something();
};

class B : public A{
void do_something() final override; // No class can override this method in further hierarchy
};
```

<h3 id="7-base-class-reference">7. Using Base Class reference</h3>
Instead of passing each of the derived class to the functions, we can pass the Base class by reference to the function. The Polymorphism would enable dynamic binding and choose the correct method to be executed. 

```C++
void display_class(Base& source){
    source.get_int();  // get_int() is a virtual function
}
Base b();
Derived d();
display_class(b); // displays derived class 
display_class(d); // displays derived class 
```

<h3 id="8-virtual-funtion-abstract-class">8. Pure Virtual Function and Abstract Class</h3>
**Pure Virtual Function:**
1. Specified with "=0" in its declaration.
```C++
virtual void display_class()=0; // pure virtual function
```
2. Typically do not provide any implementation. 

**Abstract Class:**
1. Abstract Class cannot be instantiated. 
2. There must be atleast one pure virtual function.
3. Used as Base class (Template) in the Class Hierarchies.
4. The Derived class methods must override the pure virtual function otherwise the Derived Class will also be an abstract class. Additional benefit is that it forces the Derived Class to implement the methods otherwise they become abstract class. 

```C++
class Shape{  // Abstract
public:
   virtual void draw()=0;  
   virtual void rotate()=0; 
   virtual ~Shape();
}
```

**Concrete Class:**
Used to instantiate a objects from

```C++
class Circle : public Shape {
public:
   virtual void draw() override{
      // code to draw circle 
   } 

   virtual void draw() override{
      // code to draw circle 
   }

   virtual ~Circle(); 
}
```

Thus,
```C++
Shape shape(); // Error
Shape* shape = new Shape(); // Error

Shape* shape = new Circle(); // valid 
```

<h3 id="9-interfaces">9. Abstract Class as Interfaces</h3>
Interfaces are the abstract class with all virtual methods. It acts as an template for the derived classes. It makes the derived classes compulsory to implement these methods.

Interfaces come handy for following reasons:
1. Interfaces allow programmers to be more abstract when referencing to objects. 

Example, we want to perform Blur, Brighten, Crop actions on an image. We can create an `ImageHandler` interface that can be then derived by the actions.  
```C++
class ImageHandler{
public:
   virtual void processImage(Image* input)=0;
}

class Blur : public ImageHandler {
public:
    virtual void processImage(Image* input){
       // blur image
    }
}

class Brighten : public ImageHandler {
public:
    virtual void processImage(Image* input){
       // brighten image
    }
}

class Crop : public ImageHandler {
public:
    virtual void processImage(Image* input){
       // crop image
    }
}

ImageHandler* getImageHandler(string action){
   ImageHandler* handle{nullptr}; 
   if (action=="Blur")
        handle = new Blur();
   if (action = "Crop")
        handle = new Crop();
   if (action = "Brighten")
        handle = new Brighten();
   return handle;
}
``` 

Then we can simply call 
```C++
handle = getImageHandler(action);
handle->processImage(source);
```

[Inheritance](https://github.com/sapan-ostic/programming/wiki/OOP:-Inheritence) < [Home](https://github.com/sapan-ostic/programming/wiki) > [OOD](https://github.com/sapan-ostic/programming/wiki/Object-Oriented-Design-(OOD))
[Inheritance](https://github.com/sapan-ostic/programming/wiki/OOP:-Inheritence) < [Home](https://github.com/sapan-ostic/programming/wiki) >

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
basePtr->display_class();
```
Here, the `Base::display_class()` method is called instead of `Derived::display_class()` as we have a base class pointer.
We want to use derived class methods whenever Derived class instance is created. 

Thus, polymorphism allows dynamic binding, where the program will check in runtime what the pointer is pointing to and correct method will be called.
 
<h3 id="2-using-base-class-pointers">2. Using Base Class Pointers</h3>
To solve the previous problem

<h3 id="3-static-vs-dynamic">3. Static Vs Dynamic Binding</h3>
<h3 id="4-virtual-functions">4. Virtual Functions</h3>
<h3 id="5-virtual-destructors">5. Virtual Destructors</h3>
<h3 id="6-override-final">6. Override and Final specifiers</h3>
<h3 id="7-base-class-reference">7. Using Base Class reference</h3>
<h3 id="8-virtual-funtion-abstract-class">8. Pure Virtual Function and Abstract Class</h3>
<h3 id="9-interfaces">9. Abstract Class as Interfaces</h3>

























[Inheritance](https://github.com/sapan-ostic/programming/wiki/OOP:-Inheritence) < [Home](https://github.com/sapan-ostic/programming/wiki) >
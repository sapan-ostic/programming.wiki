Creates new classes from existing class but with additional features. Example, class Geometry is inherited by class Square, Circle, etc.

```C++
class Base{ //or parent, super class
   int p1;
   int p2;
   int p3;
}

// Inheritence
class Derived:public Base{ // child, sub class
   int d1;
   int d2;
}
```

### Notes
1. Inheritence has "is-a relationship". i.e. **derived class _is a_ base class.**
   1. Public Inheritence
   2. Derived class object can be used wherever base class is used.
      ```C++
      std::vector<Derived> d {d1};
      d.push_back(Base b1);
      ```

  

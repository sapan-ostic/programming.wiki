Operator Overloading comes into play mainly when we want to overload operators for classes. 

1. Addition
```C++
Vector2 struct{
  float x,y;
  Vector2(float x, float y):
     x(x), y(y){}
  
  Vector2 operator+(const Vector2& other) const {
     std::cout <<"x: " << x << " y: " << y << std::endl;
     return Vector2(x+other.x, y+other.y);
  }

  Vector2 operator*(const Vector2& other) const {
     return Vector2(x*other.x, y*other.y);
  } 

  Vector2 a(2,3);
  Vector2 b(4,5);
  Vector2 c = a + b; // output:= x: 2 y: 3
}
```
**Note: here object left to `+` is the base struct whose methods are called. **


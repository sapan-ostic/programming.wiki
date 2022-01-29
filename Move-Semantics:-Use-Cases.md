## Move Semantics: Use Cases

### 1. Move Constructors
```C++
class String {
public:
   String() = default;

   String(const char* string){
       // User-defined constructor: Allocates memory and copy string to that buffer
       printf("Created!\n");
       size_ = strlen(string);
       data_ = new char[size_];
       memcpy(data_, string, size_);

   }
   String(const String& other){
       // Copy constructor: Allocates memory and copy string to that buffer
       printf("Copied!\n");
       size_ = other.size_;
       data_ = new char[size_];
       memcpy(data_, other.data_, size_);
   }
   ~String(){
       printf("Destroyed!\n");
       delete data_;
   }

   void Print(){
       for(uint32_t i = 0; i<size_; ++i){
           printf("%c", data_[i]);
       }
       std::cout << std::endl;
   }

private:
   char* data_;
   uint32_t size_;
};

class Entity{
public:
    Entity(const String& name)
        :name_(name){  // 2
    }
    
    void PrintName(){
        name_.Print();
    }
private: 
   String name_;
};

int main(){
    Entity entity(String("SomeName"));  // 1
    entity.PrintName();
    return 0;
}
```

So in this example, the `String("SomeName")`(1) runs the constructor first, allocating memory and then copying data "SomeName" to that buffer. Then, at (2), the copy constructor is called which copies input string into the Entity attribute `name_`. Thus, we are allocating and copying data twice. So we basically want to move data from `String("SomeName") => name_`. To do that we use move constructor as follows:
```C++
// R-value reference constructor
String(String&& other){
    printf("Moved!");
    size_ = other.size_;
    data_ = other.data_;
    other.data_ = nullptr;
    other.size_ = 0;
}
```
Also creating a move constructor for Entity class,
```C++
// R-value reference constructor
Entity (String&& other)
    :name_(std::move(other)){
}
```

### 2. Move Assignment
We use move constructor to create an object and move a value to it. What if we just want to move an entity into already existing object. For that purpose we need move assignment.
```C++
String& operator=(String&& other) noexcept {
   // Check if we are moving the same data, if yes do nothing
   if (this != &other){
      delete [] data_;
      size_ = other.size_;
      data_ = other.data_;
      other.size_ = 0;
      other.data_ = nullptr;
   }
} 

// main()
   string apple = "Apple";
   string fruit = std::move("Mango"); // move constructor
   fruit = std::move(apple); // move assignment, fruit = "apple", apple = null
```



### Notes:
1. Copy of the object is made and done by C++ in-built copy-constructors:
   1. Passed by value
   ```C++
   diplay_account(Account a){
   // a is a copy of sbi
   // use p 
   // destructor for p here
   }
   Account sbi;
   display_account(sbi);
   ```
   2. Return
   ```C++
   Account create_fd_account(){
   Account fd(0, "FD");
   return fd;  // copy of fd is returned and destructed 
   }
   ```
2. User defined Copy constructor
```C++
Account::Account(const Account &source)
    :name{source.name},
     balance{source.balance}{
}
// OR using delegation
Account::Account(const Account &source)
    :Account{source.name, source.balance}{
}
```
3. For pointer data members, pointer will be copied and not the data it pointing to. 

### Shallow Vs Deep Copy
1. memberwise copy, each member data is copied from source
2. pointer is copied, not what it is 

**Shallow Copy**
```C++
class Shallow{
private:
   int *data; // raw pointer
public:
   Shallow(int d); // constructor
   Shallow(const Shallow &source); // copy constructor
   ~Shallow(); // destructor
}

Shallow::Shallow(int d){
   data = new int; // allocate storage
   *data = d; // assign value 
}

Shallow::Shallow(const Shallow &source):
   data{source.data}{
   std::cout << "Copy constructor-shallow is called" << std::end;
}

Shallow::~Shallow(){
   delete data; // clear heap memory
   std:: cout << "Destructor is called" << std::endl;
}
```
** Problem: both data and source.data point to the same area.**
Thus, when the second pointer is destroyed/goes out of scope, the data is lost upon calling the destructor. This happens because when the memory is cleared for the first pointer it is marked as free and has garbage value.

**Deep copy**
1. Copy the pointed-to-data.
2. Each pointer will have a unique storage in the heap
3. Use deep copy when you have raw pointers in the class data member.
```C++
class Deep{
private:
   int *data; // raw pointer
public: 
   Deep(int d); //constructor
   Deep(const Deep& source); // copy constructor
   ~Deep();
}
Deep::Deep(int d){
   data = new int{d};
}

Deep::Deep(const Deep& source){
   data = new int; 
   *data = *(source.data);
}

Deep::~Deep(){
   delete data;
}
```  
 
### Move Constructor
Moves data from the source to current object and nulls out the pointer at the source. 
```C++
class Move{
private:
   int *data; 
public:
   void set_data_value(int d){*data = d;}
   int get_data_value(){return *data;}
   Move(int d); // constructor
   Move(const Move &source); // copy constructor
   Move(Move &&source); //Move Constructor
   ~Move(); // Destructor
}

Move::Move(Move &&source):
   data{source.data}{
   source.data = nullptr; 
}
```
**Note: Move constructors will called for r-values not copy constructors**
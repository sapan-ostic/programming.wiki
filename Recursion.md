## Examples 

### 1) Factorial
```c++
#include<iostream>
using namespace std;

int factorial(const int &n){
    if (n == 1)
        return 1;
    int fact_ = factorial(n-1);
    return n*fact_;
}

int main(){
    int num {};
    cout << "Enter a number: " << endl;
    cin >> num;
    int fact = factorial(num);
    cout << "Factorial of " << num << " is: " << fact << endl;
    return 0;
}
```
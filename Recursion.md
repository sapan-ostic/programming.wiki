## Examples 

### 1) Factorial
```c++
#include<iostream>
using namespace std;

int factorial(const int &n){
    if (n == 1) // Base or termination case
        return 1;
    int fact_ = factorial(n-1); // recursive case
    return n*fact_; // update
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

### 2. Check if array is polindrome 
``` c++ 
bool checkPalindrome(int *arr, int size, int start = 0, int end = 0){
    if (end == 0)
        end = size - 1;
    if (start > end)
        return true;
    if (arr[start] != arr[end]) {
        return false;
    }
    return checkPalindrome(arr, size, start + 1, end - 1 );
}
```
## Examples 

### 1. Factorial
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
**Note: The time complexity for the fibonacci problem is O(2^n).**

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

### 3. Forward and Reverse Propagation (Very useful)
``` c++
void forward(int *arr){
   if (arr[0] == '\0')
       return ;

   // Do something here 
   cout << arr[0] << endl;
   
   forward(arr+1); // next step
   return; // not required just being explicit
} 
```

``` c++
void backward(int *arr){
   if (arr[0] == '\0')
       return ;
   
   backward(arr+1); // next step

   // Do something here 
   cout << arr[0] << endl;
   return; // not required just being explicit
}
```

### 4. Print All subsequences of String
``` c++
void printAllSubsequences(string seq, string output){
    if (seq.length() == 0){
        cout << output << endl;
        return;
    }
    printAllSubsequences(seq.substr(1), output);  // (bc, _)  => (c,_), (c,b) => (_), (c), (b), (bc)
    printAllSubsequences(seq.substr(1), output + seq[0]);  // (bc, a) => (c,a), (c,ab) 
    // => (a), (ac), (ab), (abc)
}
```
```
Input: abc
Output:

c
b
bc
a
ac
ab
abc
```

### 5. Substring in String
```c++
bool isPresent(string mainString, string subString, bool continuous = 0){
   if (substring[0]=='\0' && continuous ==1)
      return 1;
   if (mainString[0] == '\0')
      return 0;
   
   bool check_ = 0;
   if (mainString[0] == substring[0]){
      continuous = 1;
      check_ = isPresent(mainString.substr(1), mainString.substr(1))
   }
   else{
      continuous = 0;
      check_ = isPresent(mainString.substr(1), mainString)
   } 
   return check_;
}
```
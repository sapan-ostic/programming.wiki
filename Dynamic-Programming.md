### Fibonacci 

```C++
// Recursion: time complexity O(2^n)
int fib(int n){
   if(n==0 || n==1)
       return 1;
   return fib(n-1)+fib(n-2);
}

//Dynammic Programming: time complexity O(n)
long fib2(long n, long *arr){
    if(n==0 || n==1){
        arr[0] = 1;
        arr[1] = 1;
        return 1;
    }    
    if (arr[n] >0)
        return arr[n];
    long output = fib2(n-1, arr) + fib2(n-2, arr);
    arr[n] = output;
    return output;    
}
``` 

### Minimum steps to 1
```C++

```


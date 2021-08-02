1. Declared as `int arr[N];`, N is the size of the array
2. Pointer to array
```C++
int arr[N]; 
int *ptr = &arr[0];
*ptr = 1; // same as arr[0] = 1;

ptr++;    // now points to arr[1]
*ptr = 2; // same as arr[1] = 2;
```
The increment in pointer value in +1byte for char and +4 byte for int. So that it could point to next element.

3. Size of array
```C++
int len = sizeof(arr)/sizeof(arr[0]);
```
```C++
int len = *(&arr+1) - arr;
```
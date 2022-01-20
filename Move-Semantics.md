## l-value & r-value

```C++
int i = 10;
```
l-value is something that takes memory while r-value is something that is temporary.
Here, `i` is an l-value. And `10` is an r-value. Another example is 
```C++
int GetValue(){ return 10;}

int main(){
   int i = GetValue();
   int a = i;
}
```
Here, `i` & `a` are l-values and function `GetValue()` returns a r-value. 


 


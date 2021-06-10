Provides library of algorithms to be used on STL.
```C++
#include <algorithm>
```
Lets define a simple vector
```C++
#include <vector>
...
std::vector<int> v {1,3,5};
```
Iterators can be used to access the elements inside the containers. 
```C++
for(auto elem:v){
   std::cout << elem << std::endl;
}

// another method
for (auto &it:v){
   std::cout << v.at(it) << std::endl;
}
```

### STL Algorithms
1. **Sort**: sort the container list
```C++
std::sort(v.begin(), v.end());
```

2. **Reverse**: reverse the container list
```C++
std::reverse(v.begin(), v.end());
```

3. **Accumulate**: take sum of all elements in container
```C++
int intial_sum = 0; // type matter here, use 0.0 for doubles
int sum = std::accumulate(v.begin(), v.end(), intial_sum); //
```
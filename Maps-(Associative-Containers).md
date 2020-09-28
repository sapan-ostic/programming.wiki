## Maps (Associative Containers)

* `std::map`
* `std::unordered_map`
* `std::multi_map`
* `std::unordered_multimap`

### `std::map m`
* definition:
   * Map: `std::map<int, string> m;`
   * pairs: `std::pair<int, string> p` or `std::make_pair (int, string) p`
* insert pair:
   * `m.insert(p);`
   * `m[key] = value;`: _can also be used to update value_
* Retrieval:
   * `m.find(key)`: finds the iterator for the pair 
   * `it->first`: key, `it->second`: value
 
* Update:
   * `m[key] = value;`: _can also be used to update value_
   * `m.at(key) - value;`: _can also be used to update value_
* Delete:
   * `m.erase(key or it)`: delete pair using key or iterator 
* useful functions:
   * `m.size()`: map size or number of keys-value pairs 
   * `m.max_size()`: max number that can be stored
   * `m.end()`: ??
   * `m.count(key)`: 1 - key exists, else 0
   * `m.clear()`: removes all  
   * `m.empty()`: 1 - not empty, else 0
 
* iterating within map
``` c++
    for (const auto &it:m)
        cout<< "key: " << it.first << ": "  << "value" << it.second;
    cout << endl;
```
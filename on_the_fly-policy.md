Defined in header ```quetzal/coalescence.h```

```cpp
struct on_the_fly;
```

***

Samples uniformly a parent among m for each of the n balls then deduce the occupancy spectrum.

### Member function

```cpp
template<typename Generator>
static auto sample(unsigned int k, unsigned int N, Generator& g)
```
### Example

```cpp
#include "quetzal/coalescence.h"
#include <random>      // std::mt19937
#include <iostream>    // std::cout
#include <algorithm>   // std::copy

int main(){

  std::mt19937 g;
  using quetzal::coalescence::occupancy_spectrum::on_the_fly;
  auto a = on_the_fly::sample(10,10, g);
  for(auto const& it : a){
    std::cout << it << " ";
  }

  return 0;
}
```
>Possible output:
```cpp
4 3 2 1 0 0 0 0 0 0 0
```
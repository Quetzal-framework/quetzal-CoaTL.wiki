Defined in header ```quetzal/coalescence.h```

```cpp
struct in_memoized_distribution;
```

***

Samples the occupancy spectrum directly in its probability distribution. Constructs the distribution only once, when sampling for a couple (n , m ) is done for first time.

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
  using quetzal::coalescence::occupancy_spectrum::in_memoized_distribution;
  auto a = in_memoized_distribution::sample(10,10, g);
  for(auto const& it : a){
    std::cout << it << " ";
  }

  return 0;
}
```
>Possible output:
```cpp
3 5 1 1 0 0 0 0 0 0 0
```
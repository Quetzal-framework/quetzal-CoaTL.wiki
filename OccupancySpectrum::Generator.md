Defined in header ```quetzal/coalescence.h```

```cpp
struct Generator;
```
***
Produces all occupancy spectra _s_ given _k_ the number of balls to be distributed among _N_ urns with uniform probability over the urns.

### Member types
Member type | Definition
----------  | ------------
occupancy_spectrum_type | The type of the occupancy spectrum generated

### Member functions
Member function | Description
----------  | ------------
[generate()](https://github.com/Becheler/quetzal/wiki/OccupancySpectrum::Generator::generate)  | Generate all configurations

### Example

```cpp
#include "quetzal/coalescence.h"

#include <iostream>
#include <algorithm> // copy
#include <iterator>  // ostream_iterator

int main(){
  using generator_type = quetzal::coalescence::occupancy_spectrum::Generator;
  using spectrum_type = generator_type::occupancy_spectrum_type;

  auto callback = [](spectrum_type const& sp){
    std::copy(sp.cbegin(), sp.cend(), std::ostream_iterator<spectrum_type::value_type>(std::cout, " "));
    std::cout << "\n";
  };

  unsigned int k = 5;
  unsigned int N = 10;

  generator_type::generate(k,N, callback);

  return 0;
}
```
> Output: 
```cpp
9 0 0 0 0 1 
8 1 0 0 1 0 
8 0 1 1 0 0 
7 2 0 1 0 0 
7 1 2 0 0 0 
6 3 1 0 0 0 
5 5 0 0 0 0 
```
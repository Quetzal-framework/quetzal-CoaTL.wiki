```cpp
template<class Callback>
static void generate(unsigned int n, unsigned int m, Callback& callback)
```
***
Generate all possible occupancy spectra when throwing _n_ balls in _m_ urns, and apply the callback function on each generated spectrum.

### Parameters
Name | Description
---------------|-------------------------------
__n__          | the number of balls
__m__          | the number of urns
__callback__   | unary operation function object that will be applied on each generated spectrum. The signature of the function should be equivalent to the following: ```Ret fun(const Generator::occupancy_spectrum_type &sp);```. The signature does not have to be ```const&```.

### Return value
As the set of all configurations grows extremely fast with _k_ and _N_, nothing is returned. Spectra retrieval is done by the callback function.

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
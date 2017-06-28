The probability of a given occupancy spectrum was given by von Mises (1939), and is described in the book "Urn models and their application: an approach to modern discrete probability theory" (by John and Kotz, 1977, p.115).

You can build a distribution from these spectra, assigning to each spectrum its probability defined by Von Mises formula.

> Defined in ```cpp #include "quetzal/coalescence/occupancy_spectrum/OccupancySpectrumDistribution.h ```

```cpp
#include "quetzal/coalescence.h"   // OccupancySpectrumDistribution
#include <random>                  // std::mt19937

int main(){

  using quetzal::coalescence::occupancy_spectrum::OccupancySpectrumDistribution;
  unsigned int k = 5;
  unsigned int N = 10;

  // Default construction
  OccupancySpectrumDistribution<> dist(k, N);
  std::cout << dist << std::endl;

  // Sample :
  std::mt19937 g;
  auto spectrum = dist(g);

  return 0;
}
```
>Output:
```cpp
P( 	[9, 0, 0, 0, 0, 1]      ) = 0.0001
P( 	[8, 1, 0, 0, 1, 0]      ) = 0.0045
P( 	[8, 0, 1, 1, 0, 0]      ) = 0.009
P( 	[7, 2, 0, 1, 0, 0]      ) = 0.072
P( 	[7, 1, 2, 0, 0, 0]      ) = 0.108
P( 	[6, 3, 1, 0, 0, 0]      ) = 0.504
P( 	[5, 5, 0, 0, 0, 0]      ) = 0.3024
```
##### Filtering for minimizing memory overload.
The number of possible configurations grows very fast with k and N, so memorizing all of them can be intractable for high k or N. As most of the configurations have extremely low output probability, you can choose to filter the spectrum according to their sampling probability, keeping only those which probability is superior to a given threshold (or other criterion). 

This is done by giving a policy-class acting as a predicate, taking the probability of the spectrum (a double) as argument and returning a boolean. 
* If the predicate is evaluated as ```true```, the spectrum and its probability will be saved in the distribution. 
* If the predicate is evaluated as ```false```, the spectrum and its probability will be discarded.

In the example below, the filtering is of poor statistical quality, but with higher k and N most of the configurations have extremely low output probability so you can discard them.

```cpp
#include "OccupancySpectrumDistribution.h"
#include <random>    // std::mt19937

int main(){

  using quetzal::coalescence::occupancy_spectrum::OccupancySpectrumDistribution;
  unsigned int k = 5;
  unsigned int N = 10;

  // Filter the occupancy spectrum with small probability.
  auto pred = [](double p){
    bool keep = false;
    if(p > 0.01){ keep = true; }
    return keep;
  };

  OccupancySpectrumDistribution<decltype(pred)> dist(k, N, pred);
  std::cout << dist << std::endl;

  return 0;
}
```
>Output:
```cpp
P( 	[7, 2, 0, 1, 0, 0]      ) = 0.072
P( 	[7, 1, 2, 0, 0, 0]      ) = 0.108
P( 	[6, 3, 1, 0, 0, 0]      ) = 0.504
P( 	[5, 5, 0, 0, 0, 0]      ) = 0.3024
```

##### Truncation of empty boxes tail of the spectrum for speed and memory optimization.

You can choose to truncate the empty tail of the occupancy spectrum, reducing memory load. Spectrum are shorter as empty urns have been retrieved, and their are faster to iterate over than their complete equivalent.

```cpp
#include "OccupancySpectrumDistribution.h"
#include <random>    // std::mt19937

int main(){

  using quetzal::coalescence::occupancy_spectrum::OccupancySpectrumDistribution;
  unsigned int k = 5;
  unsigned int N = 10;

  // Truncate the empty spectrum for memory optimization
  using quetzal::coalescence::occupancy_spectrum::RetrieveLastEmptyUrns;
  using quetzal::coalescence::occupancy_spectrum::ReturnAlwaysTrue;
  OccupancySpectrumDistribution<ReturnAlwaysTrue, RetrieveLastEmptyUrns> dist(k, N);
  std::cout << dist << std::endl;

  return 0;
}
```
>Output:
```cpp
P( 	[9, 0, 0, 0, 0, 1]      ) = 0.0001
P( 	[8, 1, 0, 0, 1] ) = 0.0045
P( 	[8, 0, 1, 1]    ) = 0.009
P( 	[7, 2, 0, 1]    ) = 0.072
P( 	[7, 1, 2]       ) = 0.108
P( 	[6, 3, 1]       ) = 0.504
P( 	[5, 5]  ) = 0.3024
```

##### Combining truncation and filtering.

```cpp
#include "OccupancySpectrumDistribution.h"
#include <random>    // std::mt19937

int main(){

  using quetzal::coalescence::occupancy_spectrum::OccupancySpectrumDistribution;
  unsigned int k = 5;
  unsigned int N = 10;

  // Truncate the empty spectrum for memory optimization
  auto pred = [](double p){
    bool keep = false;
    if(p > 0.01){ keep = true; }
    return keep;
  };

  // Add a filter for truncating the empty spectrum extremity.
  using quetzal::coalescence::occupancy_spectrum::RetrieveLastEmptyUrns;
  OccupancySpectrumDistribution<decltype(pred), RetrieveLastEmptyUrns> dist(k, N, pred);
  std::cout << dist << std::endl;

  return 0;
}
```
>Output:
```cpp
P( 	[7, 2, 0, 1]    ) = 0.072
P( 	[7, 1, 2]       ) = 0.108
P( 	[6, 3, 1]       ) = 0.504
P( 	[5, 5]  ) = 0.3024
```

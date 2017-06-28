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
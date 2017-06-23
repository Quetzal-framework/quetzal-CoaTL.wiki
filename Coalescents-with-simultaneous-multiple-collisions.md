# Mapping to urns and balls problem

## Throw lineages uniformly into parents

When k lineages coalesce in a population a size N, this can be seen as throwing k balls at random in N urns.
When time is discrete and population size is small, the probability of simultaneous multiple coalescence events can longer be considered as negligible. 

## Occupancy spectrum

### Definition
We call occupancy spectrum the vector of integers of size k+1, which the ith term gives the number of urns that contain exactly i balls.

### Example 1
Here we throw uniformly 5 balls in 10 urns. A quite likely realization of the occupancy spectrum is: 
```
6 3 1 0 0 0
```
> Meaning: 6 urns are empty (i=0 balls), 3 urns contains each 1 ball, and 1 urn contains 2 balls.
 
### Example 2
Another very unlikely output would be:
```
9 0 0 0 0 1
```
> Meaning: 9 urns contain 0 ball, 1 urns contain each 5.

### Interest of occupancy spectrum in coalescence algorithms interfaces
If lineages are undistinguishable and can be sampled uniformly at random, the occupancy spectrum abstracts the concept of a simultaneous multiple collision configuration. This is a useful interface for coalescence algorithms, as a configuration can be randomly generated in various ways.

## Generate the occupancy spectrum

### Generate on the fly
A quite obvious solution would be to initialize a zero-array of length k+1 and for each ball draw one of the m urn uniformly, and adding 1 to the sampled urn.

This algorithm is easy and takes little memory but can be quite slow has it has to generate k random value.

You can try to improve performance by [memoization techniques](https://en.wikipedia.org/wiki/Memoization), as described below.

### Sample in memoized distribution

The probability of a given occupancy spectrum was given by von Mises (1939), and is described in the book "Urn models and their application: an approach to modern discrete probability theory" (by John and Kotz, 1977, p.115).

#### Generative algorithm

We designed an algorithm to generate on the fly the set of all possible configurations arising from the coalescence of k lineages in N parents.

> Defined in ```cpp #include "quetzal/coalescence/occupancy_spectrum/Generator.h ```

```cpp 
#include <iostream>
#include <algorithm> // for copy
#include <iterator> // for ostream_iterator

int main(){
  using generator_type = quetzal::coalescence::occupancy_spectrum::Generator;
  using spectrum_type = generator_type::occupancy_spectrum_type;

  auto spectrum_handler = [](spectrum_type const& M_j){
    std::copy(M_j.begin(), M_j.end(), std::ostream_iterator<spectrum_type::value_type>(std::cout, " "));
    std::cout << "\n";
  };

  generator_type::generate(5,10, spectrum_handler);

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

#### Probability distribution construction

You can build a distribution from these spectra, assigning to each spectrum its probability defined by Von Mises formula. 

##### Filtering
The number of possible configurations grows very fast with k and N, so memorizing all of them can be intractable for high k or N. As most of the configurations have extremely low output probability, you can choose to filter the spectrum according to their sampling probability, keeping only those wich probability is superior to a given threshold (or other criterion). 

This is done by giving a policy-class acting as a predicate, taking the probability of the spectrum (a double) as argument and returning a boolean. 
* If the predicate is evaluated as ```true```, the spectrum and its probability will be saved in the distribution. 
* If the predicate is evaluated as ```false```, the spectrum and its probability will be discarded.

In the example below, the filtering is of poor statistical quality, but with higher k and N most of the configurations have extremely low output probability so you can discard them.

You can choose to truncate the empty tail of the occupancy spectrum, reducing memory load. Spectrum have no more the same length, but they still describe the same experience.

> Defined in ```cpp #include "quetzal/coalescence/occupancy_spectrum/OccupancySpectrumDistribution.h ```

```cpp
#include "OccupancySpectrumDistribution.h"
#include <random>    // std::mt19937

int main(){

  using quetzal::coalescence::occupancy_spectrum::OccupancySpectrumDistribution;
  unsigned int k = 5;
  unsigned int N = 10;

  // Default construction
  OccupancySpectrumDistribution<> dist1(k, N);
  std::cout << dist1 << std::endl;

  // Sample from it :
  std::mt19937 g;
  auto spectrum = dist1(g);

  // Truncate the empty spectrum for memory optimization
  using quetzal::coalescence::occupancy_spectrum::RetrieveLastEmptyUrns;
  using quetzal::coalescence::occupancy_spectrum::ReturnAlwaysTrue;
  OccupancySpectrumDistribution<ReturnAlwaysTrue, RetrieveLastEmptyUrns> dist4(k, N);
  std::cout << dist4 << std::endl;

  // Filter the occupancy spectrum with small probability.
  auto pred = [](double p){
    bool keep = false;
    if(p > 0.01){ keep = true; }
    return keep;
  };
  OccupancySpectrumDistribution<decltype(pred)> dist2(k, N, pred);
  std::cout << dist2 << std::endl;

  // Add a filter for truncating the empty spectrum extremity.
  OccupancySpectrumDistribution<decltype(pred), RetrieveLastEmptyUrns> dist3(k, N, pred);
  std::cout << dist3 << std::endl;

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

P( 	[9, 0, 0, 0, 0, 1]      ) = 0.0001
P( 	[8, 1, 0, 0, 1] ) = 0.0045
P( 	[8, 0, 1, 1]    ) = 0.009
P( 	[7, 2, 0, 1]    ) = 0.072
P( 	[7, 1, 2]       ) = 0.108
P( 	[6, 3, 1]       ) = 0.504
P( 	[5, 5]  ) = 0.3024

P( 	[7, 2, 0, 1, 0, 0]      ) = 0.072
P( 	[7, 1, 2, 0, 0, 0]      ) = 0.108
P( 	[6, 3, 1, 0, 0, 0]      ) = 0.504
P( 	[5, 5, 0, 0, 0, 0]      ) = 0.3024

P( 	[7, 2, 0, 1]    ) = 0.072
P( 	[7, 1, 2]       ) = 0.108
P( 	[6, 3, 1]       ) = 0.504
P( 	[5, 5]  ) = 0.3024
```

# Template algorithms

## Merge lineages conditionally to an occupancy spectrum

## Random merge experience






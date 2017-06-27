# Motivations

Large variance of population sizes in complex demographic scenarios can dissuade you from using Kingman coalescent [Kingman coalescent simulation](https://github.com/Becheler/quetzal/wiki/Kingman-coalescent) with binary merge, as the probability of simultaneous multiple coalescence events can no longer be considered as negligible. It led us to incorporate coalescent with simultaneous multiple collisions in Quetzal, allowing you to switch easily between merger types, and implement various simulation optimization strategies.

# Simulate coalescence with simultaneous multiple merge

## How to use

First, include the header : ```include "quetzal/coalescence.h"```

Then: 

```cpp
  // nodes is a user-defined container with random access iterator
  using merger_type = quetzal::coalescence::SimultaneousMultipleMerger<>; 
  auto last = merger_type::merge(nodes.begin(), nodes.end(), N, init, branch, rng);
```
### Arguments:
* ```nodes``` : the container of nodes collocated in the same deme.
* ```N``` : the population size in the deme, possibly retrieved from the demographic history object
* ```init``` : a copyable object for initializing the parent (see the Coalescence concepts)
* ```branch``` : a branching functor between parent and child (see the Coalescence concepts)
* ```rng``` : a random number generator

### Algorithm
The algorithm randomly exchanges the positions of all nodes in the given range. Then a coalescence configuration is sampled using the ```SpectrumPolicy```. For each parent having at least two children nodes, the algorithm inserts a new parent node, branches two uniformly sampled nodes and remove them from the range, then returns an iterator to the new past-the-end element.

### Return value:
An iterator to the element that follows the last element of the nodes remaining after (possibly no) coalescence.
The function cannot alter the properties of the object containing the range of elements (i.e., it cannot alter the size of an array or a container): signaling the new size of the shortened range is done by returning an iterator to the element that should be considered its new past-the-end element.
The range between first and this iterator includes all the remaining nodes in the sequence.

### Example

```cpp
#include "quetzal/coalescence.h"

#include <random>    // std::mt19937
#include <iostream>  // std::cout
#include <iterator>  // std::ostream_iterator
#include <algorithm> // std::copy


int main(){

  using node_type = int;
  std::vector<node_type> nodes = {1,1,1,1};
  unsigned int N = 3;
  std::mt19937 rng;
  using merger_type = quetzal::coalescence::SimultaneousMultiplerMerger<>;
  auto last = merger_type::merge(nodes.begin(), nodes.end(), N, node_type(), std::plus<node_type>(), rng);
  std::copy(nodes.begin(), last, std::ostream_iterator<node_type>(std::cout, " "));

  return 0;
}
```

# Customize simulation strategies

You can customize the behaviour of the simultaneous multiple merger using policy classes for creating the occupancy spectrum.

```cpp
  using merger_type = quetzal::coalescence::SimultaneousMultipleMerger<SpectrumCreationPolicy>; 
```

## Occupancy spectrum

### Definition

When _k_ lineages coalesce in a population a size _N_, this can be seen as throwing _k_ balls uniformly at random in _N_ urns.

We call occupancy spectrum the vector of integers of size k+1, which the ith term gives the number of urns that contain exactly i balls. The sum of the elements of the vector is equal to the number of urns.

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
If lineages are undistinguishable and can be sampled uniformly at random, the occupancy spectrum abstracts the concept of a simultaneous multiple collision configuration. This is a useful interface for coalescence algorithms and it can be generated in various ways.

## Generate the occupancy spectrum

### Generate on the fly
Each time that _k_ lineages has to choose a parent in _N_ parents, for each of the _k_ lineages, a parent _i_ is uniformly chosen, then the occupancy spectrum is reconstructed.

This algorithm is intuitive, linear in _k_.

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

> Defined in ```cpp #include "quetzal/coalescence/occupancy_spectrum/OccupancySpectrumDistribution.h ```

```cpp
#include "OccupancySpectrumDistribution.h"
#include <random>    // std::mt19937

int main(){

  using quetzal::coalescence::occupancy_spectrum::OccupancySpectrumDistribution;
  unsigned int k = 5;
  unsigned int N = 10;

  // Default construction
  OccupancySpectrumDistribution<> dist(k, N);
  std::cout << dist << std::endl;

  // Sample from it :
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

# Template algorithms

## Merge lineages conditionally to an occupancy spectrum

## Random merge experience






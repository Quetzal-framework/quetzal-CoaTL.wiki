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




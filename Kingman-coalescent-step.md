
# Discrete-time coalescence 

## Generation-by-generation process

### Motivations

You could be interested in coalescing lineages conditionally to a complex demography for which no continuous-time coalescent approximation holds.

Helped by Quetzal geographic and demographic facilities, you can simulate a very wide number (virtually infinite) of complex discrete-time model of demography (spatially structure, space-time heterogeneous migration, local population growth features, environmental heterogeneity...).

Once demographic history is simulated, you can perform coalescence. If the population size inside a deme is large enough, you can perform a one-generation step of binary merge, which is fast. If populations size are too small, you can use the coalescence with simultaneous multiple merge, which is more computationally heavy.

### How to use

First, include the header : ```include "quetzal/coalescence.h"```

Then: 

```cpp
  auto last = coalescence::BinaryMerger::merge(nodes.begin(), nodes.end(), N, init, branch, rng);
```
### Arguments:
* ```nodes``` : the container of nodes collocated in the same deme.
* ```N``` : the population size in the deme, possibly retrieved from the demographic history object
* ```init``` : a copyable object for initializing the parent (see the Coalescence concepts)
* ```branch``` : a branching functor between parent and child (see the Coalescence concepts)
* ```rng``` : a random number generator

### Algorithm
With probability 1/N, the function randomly exchanges the positions of all nodes in the given range, insert a new parent node, branch two uniformly sampled nodes and remove them from the range, then returns an iterator to the new past-the-end element.
With probability 1-1/N, it directly returns an iterator to the past-the-end element of the untouched sequence.

### Return value:
An iterator to the element that follows the last element of the nodes remaining after (possibly no) coalescence.
The function cannot alter the properties of the object containing the range of elements (i.e., it cannot alter the size of an array or a container): **signaling the new size of the shortened range is done by returning an iterator to the element that should be considered its new past-the-end element**.
The range between first and this iterator includes all the remaining nodes in the sequence.

# Extend to continuous-time process




The coalescence library defines algorithms and data structures for reconstructing genealogies of genes backward in time.

***

### Algorithms

Defined in header ```quetzal/coalescence.h```

Algorithm                       | Description
------------------------------- | -------------------
[__binary_merge__](https://github.com/Becheler/quetzal/wiki/binary_merge) | merge 2 randomly selected elements in a range (function template)
[__simultaneous_multiple_merge__](https://github.com/Becheler/quetzal/wiki/simultaneous_multiple_merge) |  merge nodes of a range accordingly to a specified occupancy spectrum


***

### Policies

Defined in header ```quetzal/coalescence.h```

When using quetzal coalescence models or developing your owns, it is expected you will probably need to switch from merger type from time to time. The policy classes allow you to do that by passing the desirable policy as a template parameter of your algorithm.

#### Discrete time coalescence simulation

Policy|Description
---- | -----
[__BinaryMerger__](https://github.com/Becheler/quetzal/wiki/Kingman-coalescent) | possibly merge 2 randomly selected elements in a range (class template)
[__SimultaneousMultiplerMerger__](https://github.com/Becheler/quetzal/wiki/Coalescents-with-simultaneous-multiple-collisions) | sample an occupancy spectrum and merge elements (class template)

***

### Containers

Defined in header ```quetzal/coalescence.h```

Although coalescence library algorithms are generic and do not depend on specific types, the implementation of some complex models specificities can be difficult. The generic containers presented here can ease your work in manipulating complex data structures with quetzal algorithms. However we encourage to develop more efficient case-specific data structures.

Container                       | Description
------------------------------- | -------------------
 __Tree__                       | represent a tree topology (class template)
 __Forest__                     | geolocated collection of trees (class template)

***

### Occupancy Spectrum

When coalescing _k_ lineages with uniform coalescence probability in _N_ parents, the coalescence can be abstracted in an occupancy spectrum, a vector giving the number of parents having a given number of children.
Occupancy spectra are used for multiple merge algorithms.

#### Definition

When _k_ lineages coalesce in a population a size _N_, this can be seen as throwing _k_ balls uniformly at random in _N_ urns.

We call occupancy spectrum the vector of integers of size k+1, which the ith term gives the number of urns that contain exactly i balls. The sum of the elements of the vector is equal to the number of urns.

#### Example 1
Here we throw uniformly 5 balls in 10 urns. A quite likely realization of the occupancy spectrum is: 
```
6 3 1 0 0 0
```
> Meaning: 6 urns are empty (i=0 balls), 3 urns contains each 1 ball, and 1 urn contains 2 balls.
 
#### Example 2
Another very unlikely output would be:
```
9 0 0 0 0 1
```
> Meaning: 9 urns contain 0 ball, 1 urns contain each 5.

#### Interest of occupancy spectrum in coalescence algorithms interfaces
If lineages are undistinguishable and can be sampled uniformly at random, the occupancy spectrum abstracts the concept of a simultaneous multiple collision configuration. This is a useful interface for coalescence algorithms. A spectrum can be obtained from various ways, encapsulated in policy classes defining the member ```static OccupancySpectrum Policy::sample(unsigned int k, unsigned int N)```

Policy                       | Description
-----------------------------|--------------------
on_the_fly                   | distribute _k_ lineages in _N_ urns and deduce the spectrum.
in_memoized_distribution     | sample a spectrum in the probability distribution parametrized by _k_ and _N_, construct the distribution only at first sample.
  
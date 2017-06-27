The coalescence library defines algorithms and data structures for reconstructing genealogies of genes backward in time.

### Algorithms

Defined in header ```quetzal/coalescence.h```

* __binary_merge__: merge 2 randomly selected elements in a range (function template)
* __simultaneous_multiple_merge__: merge nodes of a range accordingly to a specified occupancy spectrum

### Discrete-time coalescence policies

Defined in header ```quetzal/coalescence.h```
When using quetzal coalescence models or developing your owns, it is expected you will probably need to switch from merger type from time to time. The policy classes allow you to do that by passing the desirable policy as a template parameter of your algorithm.

* [__BinaryMerger__](https://github.com/Becheler/quetzal/wiki/Kingman-coalescent): possibly merge 2 randomly selected elements in a range, conditionally to N (class template)
* [__SimultaneousMultiplerMerger__](https://github.com/Becheler/quetzal/wiki/Coalescents-with-simultaneous-multiple-collisions): sample an occupancy spectrum and merge elements accordingly (class template)

### Containers

Defined in header ```quetzal/coalescence.h```

Although coalescence library algorithms are generic and do not depend on specific types, the implementation of some complex models specificities can be difficult. The generic containers presented here can ease your work in manipulating complex data structures with quetzal algorithms. However we encourage to develop more efficient case-specific data structures.

* __Tree__: represent a tree topology (class template)
* __Forest__: geolocated collection of trees (class template)
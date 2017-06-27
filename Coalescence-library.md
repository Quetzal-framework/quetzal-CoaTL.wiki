The coalescence library defines algorithms and data structures for reconstructing genealogies of genes backward in time.

### Containers

Defined in header ```quetzal/coalescence.h```

* __Tree__: collection of nodes (class template)
* __Forest__: geolocated collection of trees (class template)

### Algorithms

Defined in header ```quetzal/coalescence.h```

* __binary_merge__: merge 2 randomly selected elements in a range (function template)
* __simultaneous_multiple_merge__: merge nodes of a range accordingly to a specified occupancy spectrum

### Discrete-time coalescence policies

Defined in header ```quetzal/coalescence.h```

* __BinaryMerger__: possibly merge 2 randomly selected elements in a range, conditionally to N (class template)
* __SimultaneousMultiplerMerger__: sample an occupancy spectrum and merge elements accordingly (class template)

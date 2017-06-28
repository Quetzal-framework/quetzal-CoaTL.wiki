## Generate the occupancy spectrum

### Generate on the fly
Each time that _k_ lineages has to choose a parent in _N_ parents, for each of the _k_ lineages, a parent _i_ is uniformly chosen, then the occupancy spectrum is reconstructed.


You can try to improve performance by [memoization techniques](https://en.wikipedia.org/wiki/Memoization), as described below.

### Sample in memoized distribution

The probability of a given occupancy spectrum was given by von Mises (1939), and is described in the book "Urn models and their application: an approach to modern discrete probability theory" (by John and Kotz, 1977, p.115).



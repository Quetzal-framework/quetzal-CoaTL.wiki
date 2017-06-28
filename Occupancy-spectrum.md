
When coalescing _k_ lineages with uniform coalescence probability in _N_ parents, if lineages are undistinguishable and can be sampled uniformly at random, the occupancy spectrum abstracts the concept of a simultaneous multiple collision configuration. It can be seen as a vector giving the number of parents having a given number of children.
Occupancy spectra are used for various multiple merge algorithms.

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

A spectrum can be obtained from various ways, encapsulated in policy classes defining the member ```static OccupancySpectrum Policy::sample(unsigned int k, unsigned int N)```

Policy                       | Description
-----------------------------|--------------------
on_the_fly                   | distribute _k_ lineages in _N_ urns and deduce the spectrum.
in_memoized_distribution     | sample a spectrum in the probability distribution parametrized by _k_ and _N_, construct the distribution only at first sample.
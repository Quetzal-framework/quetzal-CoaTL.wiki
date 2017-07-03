Under some hypothesis, the occupancy spectrum abstracts the concept of a simultaneous multiple collision configuration.

When coalescing _k_ lineages with uniform coalescence probability in _N_ parents, if lineages are undistinguishable and can be sampled uniformly at random, a step of a discrete-time coalescence process can be seen as throwing _k_ balls uniformly at random in _N_ urns.

We call occupancy spectrum the vector of integers of size _k+1_, which the _i_ th term gives the number of urns that contain exactly _i_ balls. The sum of the elements of the vector is equal to _N_.

It can be seen as a vector giving the number of parents having a given number of children.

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

Occupancy spectra are used for various multiple merge algorithms. They can be constructed using a generative algorithm, and they can be sampled from a pseudo-random distribution parametrized by _k_ and _N_.

When _k_ lineages coalesce in a population a size _N_, this can be seen as throwing _k_ balls uniformly at random in _N_ urns.

We call occupancy spectrum the vector of integers of size k+1, which the _i_th term gives the number of urns that contain exactly _i_ balls. The sum of the elements of the vector is equal to the number of urns.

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

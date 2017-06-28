
When coalescing _k_ lineages with uniform coalescence probability in _N_ parents, if lineages are undistinguishable and can be sampled uniformly at random, the occupancy spectrum abstracts the concept of a simultaneous multiple collision configuration. It can be seen as a vector giving the number of parents having a given number of children.
Occupancy spectra are used for various multiple merge algorithms.


A spectrum can be obtained from various ways, encapsulated in policy classes defining the member ```static OccupancySpectrum Policy::sample(unsigned int k, unsigned int N)```

Policy                       | Description
-----------------------------|--------------------
on_the_fly                   | distribute _k_ lineages in _N_ urns and deduce the spectrum.
in_memoized_distribution     | sample a spectrum in the probability distribution parametrized by _k_ and _N_, construct the distribution only at first sample.
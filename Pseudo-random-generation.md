Defined in ```"quetzal/coalescence.h"```

Generating an occupancy spectrum can be done in more than one way. 

Choosing the best alternative depends on your needs. 

The two policy classes below can help you two build flexible algorithms parametrized on the spectrum generation policy.

You can extend and build other policy classes, provided they fulfil the requirement of defining a public static member ```template<Generator> static OccupancySpectrum Policy::sample(unsigned int n, unsigned int m, Generator& g)```

Policy                    | Description
--------------------------|-------------------
[on_the_fly](https://github.com/Becheler/quetzal/wiki/on_the_fly-policy)                | Samples uniformly a parent among _m_ for each of the _n_ balls then deduce the occupancy spectrum
[in_memoized_distribution](https://github.com/Becheler/quetzal/wiki/in_memoized_distribution-policy)  | Samples the occupancy spectrum directly in its probability distribution. Constructs the distribution only once, when sampling for a couple (_n_ , _m_ ) is done for first time.



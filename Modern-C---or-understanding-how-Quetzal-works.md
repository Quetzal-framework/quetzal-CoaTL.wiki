# Intro

If you are unfamiliar with modern C++ style (lambdas, auto type inference, compile-time versus runtime polymorphism etc..), you should probably first check [this page](https://msdn.microsoft.com/en-us/library/hh279654.aspx), then we hope this page will give you some usefull tips to quickly jump into Quetzal.

Some usefull ressources are listed further if you want to know more about modern C++ !

# A simple coalescence example

> Imagine you sampled five gene copies at time t, and you want to simulate a one-generation step of coalescence in a standard Wright-Fisher model of size N.

Did you get it ? Yes ? Are you sure, really ?

You surely intuitively understood what is meant by _gene copies_, _generation_ and _coalescence_, for sure, but you did not ask yourself :

* if the gene copies were integers or character strings. 
* if time was encoded using JJMMYY, JJMMYYYY or a simple integer.
* what was the exact meaning of a coalescence event in terms of data manipulation. 

Do not panic, your (absence of) reaction was perfectly fine ! You abstracted all these silly details away, because they are quite irrelevant for having a good understanding of the general problem.

## Understanding why details are soooo boring/dangerous

Definitely, we do not need to precise these _implementation details_ so early, because : 
1. details are useless when defining or manipulating general concepts (such as coalescence algorithms).
2. details have the bad habit to be case specific (for sure you will want a different representation of gene copies than your colleague!).

Because we can not anticipate what you will want, the **general interfaces** used in Quetzal let you great freedom in defining the data structures you use in the coalescence process and the operations used for reconstructing the genealogy. You will be totally fine at finding an optimal but **case-specific implementation** of data for solving your problem efficiently ! :+1: 

In two words : we give you the general algorithm, you supply the specific-case data.

Let's have a look at what makes this awesome !

## Examples
### Couting the leaves of a tree

If you are interested in the number of genes copies sharing a same ancestor at a given time, very basic stuffs will do the trick : 
1. Create 5 nodes with value 1 (nodes are integers) at time 0 (time is integer)
2. When a coalescence event occurs, initialize the new parent with 0 value (using integer default constructor).
3. Define the branching of a child node A to a parent node B as a sum operand taking B as first argument and A as second argument.

```cpp
#include "quetzal/coalescence.h"
#include <random> // std::mt19937
#include <iostream> // std::cout
#include <iterator> // std::ostream_iterator
#include <algorithm> // std::copy


int main(){

  using coalescence::BinaryMerger;
  using node_type = int;
  std::vector<node_type> nodes = {1,1,1,1,1};
  std::mt19937 rng;

  auto init = node_type(); // parent initialization with 0 value
  auto branching = [](T parent, T child){ return parent + child;};

  auto last = BinaryMerger::merge(nodes.begin(), nodes.end(), N, init, branching, rng);

  std::cout << "\nAfter one binary merge generation:\n";
  for(auto it = nodes.begin(); it != last; ++it){
    std::cout << *it << std::endl;
  }

return 0;
}
```


### Collecting the coalescence times
If you are interested in studying the distributions of some quantities related to the exact topology of the gene genealogies, you surely will have to use more advanced data structure to represent the nodes of the genealogies, and you will need to define the coalescence event as a branching process between nodes.



This can be a bit tricky at first time, but this provides an excellent flexibility, and you you can customise your data structure to obtain awesome speed !
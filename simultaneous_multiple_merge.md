Defined in header ```quetzal/coalescence.h```

***

```cpp
template<
class BidirectionalIterator, 
class T, 
class BinaryOperation, 
class OccupancySpectrum, 
class Generator
>
BidirectionalIterator
simultaneous_multiple_merge(BidirectionalIterator first, BidirectionalIterator last,
                            T init, OccupancySpectrum const& sp, BinaryOperation op, Generator& g)
```

***
Randomly permute all elements in the range [first, last), then use the occupancy spectrum to create parents, branching to them children and return a past the end iterator for the new range.
 
### Parameters
Name | Description
---------------|-------------------------------
__first__      | iterator at the begin of the range
__last__       | iterator to the past-the-end element.
__init__       | the value at which parent is initialized
__sp__         | the occupancy spectrum giving the coalescence configuration. The OccupancySpectrum class should define the members ```cbegin()``` and ```cend()```, returning constant ForwardIterators. The spectrum should comply the constraints of an occupancy spectrum.
__op__         | binary operation function object that will be applied for branching a child to its parent. The binary operator takes the parent value a (initialized to init) and the value of the child b. The signature of the function should be equivalent to the following: ```Ret fun(const Type1 &parent, const Type2 &child);```

### Return value
An iterator to the element that follows the last element of the nodes remaining after coalescence. The function cannot alter the properties of the object containing the range of elements (i.e., it cannot alter the size of an array or a container): signaling the new size of the shortened range is done by returning an iterator to the element that should be considered its new past-the-end element. The range between first and this iterator includes all the remaining nodes in the sequence.

### Possible implementation
```cpp
  template<class BidirectionalIterator, class T, class BinaryOperation, class OccupancySpectrum, class Generator>
  auto simultaneous_multiple_merge(BidirectionalIterator first, BidirectionalIterator last,
                                   T init, OccupancySpectrum const& sp, BinaryOperation op, Generator& g) {
      std::shuffle(first, last, g);

       // directly go to binary merge.
      auto m_it = sp.cbegin();
      std::advance(m_it, 2);
      int j = 2;

      while(m_it != sp.cend()){
        for(unsigned int i = 1; i <= *m_it; ++i){ // loop on the m_j parents
          *first = op(init, *first);
          for(int k = 1; k < j; ++k){ // loop on the others children
            *first = op(*first, *(--last));
          }
          ++first;
        }
        ++j;
        ++m_it;
      }
      return last;
  }
```

### Example
```cpp
#include "quetzal/coalescence.h"

#include <random>     // std::mt19937
#include <iostream>   // std::cout
#include <iterator>   // std::ostream_iterator
#include <algorithm>  // std::copy
#include <functional> // std::plus

int main(){

  using node_type = int;
  std::vector<node_type> nodes = {1,1,1,1,1};
  
  // 99 parents with no child, 1 parent with 2 children, 1 parent with 3 children
  std::vector<unsigned int> sp = {98,0,1,1}; 
  
  node_type init;
  std::mt19937 rng;

  using quetzal::coalescence::simultaneous_multiple_merge;
  auto last = simultaneous_multiple_merge(nodes.begin(), nodes.end(), init, sp, std::plus<node_type>(), rng);

  std::copy(nodes.begin(), last, std::ostream_iterator<node_type>(std::cout, " "));
  return 0;
}
```
>Output:
```3 2```
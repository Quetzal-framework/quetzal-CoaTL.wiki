Defined in header ```quetzal/coalescence.h```

***
```cpp
  template<class BidirectionalIterator, class T, class BinaryOperation, class Generator>
  BidirectionalIterator binary_merge(BidirectionalIterator first, BidirectionalIterator last, 
                                     T init, BinaryOperation const& binary_op, Generator& g)
```
***

### Parameters

### Return value
Output iterator to the element past the last element transformed.

### Possible implementation
```cpp
  template<class BidirectionalIterator, class T, class BinaryOperation, class Generator>
  auto binary_merge(BidirectionalIterator first, BidirectionalIterator last, T init, BinaryOperation const& binary_op, Generator& g){
      std::shuffle(first, last, g);
      *first = binary_op(init, *first);
      *first = binary_op(*first, *(--last));
    return last;
  }
```
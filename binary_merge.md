Defined in header ```quetzal/coalescence.h```

***
```cpp
template
<
class BidirectionalIterator, 
class T,
class BinaryOperation,
class Generator
>
BidirectionalIterator 
binary_merge(BidirectionalIterator first, BidirectionalIterator last, 
             T init, BinaryOperation op, Generator& g)
```
### Parameters
Name | Description
---------------|-------------------------------
__first__      | iterator at the begin of the range
__last__       | iterator to the past-the-end element.
__init__       | the value at which parent is initialized
__op__         | binary operation function object that will be applied for branching a child to its parent. The binary operator takes the parent value a (initialized to init) and the value of the child b. The signature of the function should be equivalent to the following: ```Ret fun(const Type1 &parent, const Type2 &child);```

### Return value
Past-the-end iterator for the new range of values

### Possible implementation
```cpp
  template<class BidirectionalIterator, class T, class BinaryOperation, class Generator>
  auto binary_merge(BidirectionalIterator first, BidirectionalIterator last, T init, BinaryOperation op, Generator& g){
      std::shuffle(first, last, g);
      *first = op(init, *first);
      *first = op(*first, *(--last));
    return last;
  }
```
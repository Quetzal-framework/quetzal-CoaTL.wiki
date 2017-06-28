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

***
Randomly permute all elements in the range [first, last), then create a parent, branch to it the first element in the range, assign the parent to it, then branch the last element in the range to the parent, and return a past the end iterator for the new range.
 
### Parameters
Name | Description
---------------|-------------------------------
__first__      | iterator at the begin of the range
__last__       | iterator to the past-the-end element.
__init__       | the value at which parent is initialized
__op__         | binary operation function object that will be applied for branching a child to its parent. The binary operator takes the parent value a (initialized to init) and the value of the child b. The signature of the function should be equivalent to the following: ```Ret fun(const Type1 &parent, const Type2 &child);```

### Return value
An iterator to the element that follows the last element of the nodes remaining after coalescence. The function cannot alter the properties of the object containing the range of elements (i.e., it cannot alter the size of an array or a container): signaling the new size of the shortened range is done by returning an iterator to the element that should be considered its new past-the-end element. The range between first and this iterator includes all the remaining nodes in the sequence.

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
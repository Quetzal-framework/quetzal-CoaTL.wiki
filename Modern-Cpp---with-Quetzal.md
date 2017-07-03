## Introduction

Quetzal is implemented using modern C++ style. This style can be puzzling if you come from C or if you are used to think at C++ as "C with classes".

This page is not a tutorial for modern C++ practices, but it aims at illustrating the C++ modern style with some real-cases problems arising from coalescence study. Hopefuly it will give you some usefull tips to quickly jump into Quetzal.

If you are unfamiliar with modern C++ style (iterators, lambdas, auto type inference, compile-time versus runtime polymorphism etc...), you should probably first check [this page](https://msdn.microsoft.com/en-us/library/hh279654.aspx): this will give you an overview of the main points of modern C++. If you want to know more about modern C++, some useful resources are listed [here](https://stackoverflow.com/questions/388242/the-definitive-c-book-guide-and-list). 

If you already know all these stuffs, you still could be interested by some Quetzal features exposed here (check the source code). Of course feel free to contact us for any feedback or improvements !

Because we think it's a key point in understanding how powerful modern C++ can be (and from here Quetzal), let's think a while about this wonderful difference between computers and humans : the abstraction !

## What are implementation details and abstraction ?

> Imagine you sampled gene copies at time t, and you want to simulate a one-generation step of coalescence in a standard Wright-Fisher model of size N.

Did you get it ? Yes ? Are you sure, really ? :wink:

You surely intuitively understood what is meant by _gene copies_, _generation_ and _coalescence_. Interestingly you did not ask yourself :

* if the gene copies were integers or character strings. 
* if time was encoded using JJMMYY, JJMMYYYY or a simple integer.
* what was the exact meaning of a coalescence event in terms of data manipulation. 

Do not panic, your (absence of) reaction was perfectly fine ! :relieved: You abstracted all these silly details away, because they are irrelevant for having a good understanding of the general problem. 

These details are called **implementation details**.

Actually, focusing on implementation details can greatly hit the quality of your code, in terms of robustness, efficiency, extensibility, readability and intellectual overhead ! :fearful:

Writing code without specifying these implementation details is called **abstraction**. This can help you to build programs better and faster.

**Why ?**

We humans are much more comfortable with abstract concepts, whereas computers are so incredibly good at handling intimidating number of details. You will surely feel at ease when manipulating concepts tightly linked with your research topics (landscape, nodes, mergers, distributions...). You are certainly not interested in fearsome internal details of the computer (integers and bits, arrays, adresses...). Modern C++ offers ways to reconcile these two different worlds making possible to write efficient code with very pleasant levels of abstraction.

> Tip: Abstraction allows you to focus on your problem coalescence, landscape, or geographical coordinate vocabulary without caring about pointers, tables, lists, or other changing details as geographical projection system.

## Understanding why precising details should be delayed as much as possible

Definitely, we do not need to precise _implementation details_ too early, because : 
1. details are useless when defining or manipulating general concepts (such as coalescence algorithms).
2. details have the bad habit to be very case specific (for sure you will want a different representation of gene copies than your colleague!).
3. details use to change **very** frequently, while your general purpose stay quite unchanged.

Because we can not anticipate what you will want, we used **abstract interfaces** in Quetzal for letting you great freedom in defining the data structures you use in the coalescence process and the operations used for reconstructing the genealogy. You will be totally fine at finding optimal (but case-specific) implementation details for solving your problem efficiently ! :+1: 

We do that using generic programming with templates.

> In two words : we give you the general algorithm, you supply the specific-case data.

You could think that we are imposing you more work. Actually, it's the reverse: we alleviate you from the tedious task to copy and paste ten times the same algorithm changing some minor intern details (with all the potential bugs and the maintenance burden that could arise from such major code duplication).

Let's have a look at what makes this awesome !

## Examples

Here we present three real-case problems we had to deal with at some point of our project : count the leaves of a genealogical tree, change the data type for coalescence algorithms, and construct the Newick formula of a tree.

* You will see that switching from one problem to another can be done with very little amount of modification. That's good :+1: 
* Without abstraction and use of template techniques, you would have had even more work to do, either hindering efficiency or rewriting dozens of lines for adapting the algorithms to each new case you encounter. That would have been very bad, if not infeasible ! :-1: 

### Counting the leaves of a tree

Let's assume that for some reason you are interested in the number of genes copies sharing a same ancestor after one generation of coalescence backward in time. In this case, very basic stuffs will do the trick : 
1. Create 4 nodes with value 1 (nodes are integers) at time 0 (time is integer)
2. When a coalescence event occurs, the new parent is initialized with a 0 value, and later receives the sum of the connected children.
3. Define the branching of a child node A to a parent node B as a sum operand taking B as first argument and A as second argument.
4. Use a stochastic binary merge algorithm. If N is small enough, it will likely draw two nodes at random in the range given by [iterators](https://msdn.microsoft.com/en-us/library/k3tf6509.aspx), merge them into a new node, and give you back the new last iterator.
5. You can access the new configuration by iterating on the collection of nodes, using the returned last iterator.

```cpp
#include "quetzal/coalescence.h"

#include <random>    // std::mt19937
#include <iostream>  // std::cout
#include <iterator>  // std::ostream_iterator
#include <algorithm> // std::copy


int main(){

  using node_type = int;
  std::vector<node_type> nodes = {1,1,1,1};
  unsigned int N = 3;

  node_type init;
  // this is called a lambda, a usefull small local function object:
  auto branch = [](node_type parent, node_type child){ return parent + child;};

  std::mt19937 rng;
  auto last = coalescence::BinaryMerger::merge(nodes.begin(), nodes.end(), N, init, branch, rng);
  // this is a standard way to print the nodes collection
  std::copy(nodes.begin(), last, std::ostream_iterator<node_type>(std::cout, " "));

  return 0;
}
```
>Output:
```2 1 1```



### Manipulating strings with coalescence algorithms

Instead of integers, you could have used strings. So we want to achieve [polymorphism](https://stackoverflow.com/questions/5854581/polymorphism-in-c).

We could have rewritten entirely the same algorithm overloaded for strings, but this is certainly not the way to go: we can not write a new version of an algorithm each time that an user wants to use a new data type ! 

We could have used OOP and inheritance for achieving polymorphism at runtime using virtual functions, but this would have had undesirable side effects:
* Your new data type should inherit from an ancestor class (more work for you)
* Basic types (integers, strings...) can not inherit from user-defined classes, so you would have to build wrapper class just for them (more work for you)
* Use of virtual functions can hinder efficiency (more computation time for you)

So we used _templates_ for compile time polymorphism, which makes things easy to change !

Just add the ```#include <string>``` directive, and rewrite the nodes type definition : 
```cpp
  // ...
  using node_type = std::string;
  std::vector<node_type> nodes = {"a","b","c","d"};
  // ...
```
Default string constructor (for the parent initialization) returns an empty string. Coalescence will be performed calling the plus-operator between the parent and the child string. The operator ```string::operator+(string)``` is defined by the string class, and means a concatenation:
>Output:
```cd b a```

So, just by changing one detail (the type of the node) and two lines, we totally changed the meaning of a coalescence event !

This is interesting because it means you can very easily switch between data representations, with minor changes on the code. :+1: 

> Tip : As much as you can, try to forget the type of the data that you manipulate, using type deduction with ```auto``` or type aliasing with ```using``` keyword (as we did using a new type name ```node_type``` for aliasing ```std::string```. Very soon you will be able to write very robust code :1st_place_medal:

### Constructing a Newick formula

When simulating genealogical trees, it can be very frustrating not to be able to visualize them, especially if we have an interest in topological properties : data visualization is not the strongest point of C++ ! 

Fortunately, we saw that manipulating strings with coalescence was very easy, so we can make the coalescence algorithm build a Newick formula and export it to a dedicated platform for tree visualization (like this [cool site](http://trex.uqam.ca/index.php?action=newick&project=trex)) !

We just need to change the branching function to make it build the newick formula piece by piece, and to add a ```while``` statement to coalesce until MRCA is found. 

```cpp
#include "quetzal/coalescence.h"

#include <random>    // std::mt19937
#include <iostream>  // std::cout
#include <iterator>  // std::ostream_iterator
#include <algorithm> // std::copy
#include <string>

int main(){

  using node_type = std::string;
  std::vector<node_type> nodes = {"a","b","c","d"};
  unsigned int N = 100;

  node_type init;

  auto branch = [](node_type parent, node_type child){
    if(parent.size() == 0) return "(" + child;
    else return parent + "," + child + ")";
  };

  std::mt19937 rng;
  auto last  = nodes.end();
  while(std::distance(nodes.begin(), last) > 1){
    last = coalescence::BinaryMerger::merge(nodes.begin(), last, N, init, branch, rng);
  }

  std::copy(nodes.begin(), last, std::ostream_iterator<node_type>(std::cout, " "));

  return 0;
}
```
>Output:
```((c,d),(a,b))```

## Conclusion

Through these very simple examples of binary coalescence (we apologize to statisticians for using binary merge approximation with so small population sizes :grin: ), we hope you now begin to understand how handy it can be to use Quetzal algorithms.

> You can tackle an open-ended number of situations using the same algorithm, without loss of efficiency, if you provide the data to treat and the way you want the algorithm to manipulate them.
> Keep in mind that details use to change frequently, whereas the general purpose of your program will not change. Abstraction can help you in writing code that is able to resist these changes.

Modern C++ can be a bit strange at first glance for those used to older styles, but it has enormous advantages. If you are not familiar, just keep reading, learning, coding, you will discover awesome features ! :wink:
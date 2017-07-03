Defined in header ```quetzal/coalescence.h```

```cpp
template<class CellT>
class Tree;
```
Template container class for representing tree structure like gene genealogies. Each node of the genealogy contains a user-defined data type ```CellT```. This is a flexible way for extend the use to any arbitrary complex information you would like to store while reconstructing a coalescent for further retrieval (geographic position of the nodes, allelic state, time ...). It supports [move semantics](https://stackoverflow.com/questions/3106110/what-are-move-semantics) so it is possible to manipulate trees without copying the whole genealogies all the time.

### Member function
Name | Description
-------------| ----------------------
[(constructor)](https://github.com/Becheler/quetzal/wiki/coalescent::Tree::Tree()) | constructs the tree.
(destructor)  | destructs the tree.
operator=     | assigns value to a tree.
[cell](https://github.com/Becheler/quetzal/wiki/coalescence::Tree:cell())          | access tree cell.
add_child     | adds a subtree to the tree.
has_parent    | checks whether the tree is a subtree of another tree.
has_children  | checks whether the tree has subtrees.
pre_order_DFS | applies a function object to each node in a depth first search.
access_leaves_by_DFS | applies a function object to each leaves in a depth first search.

### Example

```cpp
#include "quetzal/coalescence.h"

#include <string>
#include "assert.h"
#include <iostream>
int main(){

	using quetzal::coalescence::Tree;
	using std::string;

	/**
	 * Initialization
	 */

	// initialization by default constructor
	Tree<int> first;
	Tree<int> second;
	// assignment by move assignment operator
	first = std::move(second);

	// initialization copying cell
	int a = 3;
	Tree<int> A(a);

	// initialization moving cell
	Tree<int> B(std::move(a));


	/**
	 * Topology edition
	 */

	/* Expected topology :
	 *            a
	 *           /\ \
	 *          b  d e
	 *         /      \\
	 *        c       f g
	 */

	// From root to leaves construction

	Tree<string> root;
	assert(root.cell() == "");

	root.cell() = "a";
	assert(root.cell() == "a");

	root.add_child("b").add_child("c");
	const auto & d = root.add_child("d");
	assert(d.has_parent());

	// From leaves to root construction
	Tree<string> f("f");
	Tree<string> g("g");

	std::vector<Tree<string>> children;

	children.push_back(std::move(f));
	children.push_back(std::move(g));

	Tree<string> e("e", std::move(children));

	// Rebranching subtree
	root.add_child(std::move(e));

	/*
	 * Using traversals
	 */

	// Depth First Search Algorithm
	std::vector<string> expected_data = {"a","b","c","d","e","f","g"} ;
	std::vector<string> v;

	auto treatment = [&v](string s){ v.push_back(s); };

	root.pre_order_DFS(treatment);

	assert(v == expected_data);
	v.clear();

	// Access leaves by DFS
	std::vector<string> expected_children_data = {"c","d","f","g"};

	root.access_leaves_by_DFS(treatment);

	assert(v == expected_children_data);

	return 0;
}
```
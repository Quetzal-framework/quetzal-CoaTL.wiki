Signature | Remark
----------|-------------------
```Tree();```   | CellT must be default constructible
```Tree(const CellT& cell);``` | CellT must be copy constructible.
```Tree(CellT&& cell) noexcept;``` | CellT must be move constructible.
```Tree(Tree<CellT>&& other) noexcept;``` |  CellT must be move constructible.
```Tree(CellT&& cell, std::vector<Tree<CellT>>&& children) noexcept;``` | CellT must be move constructible.

***

### Example
```cpp
#include "quetzal/coalescence.h"

#include <string>
#include "assert.h"
#include <iostream>

int main(){

	using quetzal::coalescence::Tree;
	using std::string;

	// initialization by default constructor
	Tree<int> first;
	Tree<int> second(std::move(first));

	// initialization copying cell
	int a = 3;
	Tree<int> A(a);

	// initialization moving cell
	Tree<int> B(std::move(a));

        // initializatioon moving children
	std::vector<Tree<string>> children("a","b");
	Tree<string> e("e", std::move(children));

        return 0;
}
```
Signature | Description
----------|--------------
```const CellT& Tree<CellT>::cell() const;``` | Read-only data access
```CellT& Tree<CellT>::cell();``` | Read-and-write data access

Access to data member.

### Example

```cpp
#include "quetzal/coalescence.h"

#include <string>
#include "assert.h"
#include <iostream>

int main(){
  using coordinate_type = std::string;
  using time_type = unsigned int;
  using cell_type = std::pair<coordinate_type, time_type>;

  // store data
  using quetzal::coalescence::Tree;
  cell_type c("Paris", 2017);
  Tree<cell_type> tree(c);
  
  // retrieve data
  std::cout << tree.cell().first << " " << tree.cell().second << std::endl;

  // mute data
  tree.cell().second = 2018;
  std::cout << tree.cell().first << " " << tree.cell().second << std::endl;

  return 0;
}
```
>Output:
```cpp
Paris 2017
Paris 2018

```
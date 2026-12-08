# Move Semantics

Move semantics transfer ownership of resources instead of copying them.

```cpp
#include <string>
#include <utility>

std::string makeName() {
    std::string result = "C++ student";
    return result;
}

int main() {
    std::string name = makeName();
    std::string moved = std::move(name);
}
```

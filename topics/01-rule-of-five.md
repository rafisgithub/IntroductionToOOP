# Rule of Five

The Rule of Five describes the five special member functions needed when a class manually manages resources: destructor, copy constructor, copy assignment, move constructor, and move assignment.

```cpp
#include <memory>

class Buffer {
    std::unique_ptr<int[]> data;
public:
    Buffer() = default;
    ~Buffer() = default;
    Buffer(const Buffer& other) : data(other.data ? std::make_unique<int[]>(10) : nullptr) {}
    Buffer& operator=(const Buffer& other) {
        if (this != &other) data = other.data ? std::make_unique<int[]>(10) : nullptr;
        return *this;
    }
    Buffer(Buffer&&) noexcept = default;
    Buffer& operator=(Buffer&&) noexcept = default;
};
```

# unpack-range
Welcome to the unpack-range wiki!

# About
This library provides range decomposition/unpacking into structured bindings, in a composable manor.

This library is:
- Single header only
- No external dependency
- Lightweight
- Portable
- Tiny (< 100 loc)
- Entirely constexpr
- Free from any namespace/ADL polution
- Free from any preprocessor, codegen, or hacks.
- Free from any nested errors (everything is strictly restraint)

# Example
```cpp
auto range = std::vector{1, 2, 3, 4, 5};
auto [first, second, rest] = range | std::views::reverse | unpack_range::as_elements_with_rest<2>;
```

# Contents
- as_elements // unpack n elements from a given range
- as_elements_with_rest // unpack n elements and the remaining subrange of a given range
- as_iterators // unpack n iterators from a given range
- as_iterators_with_rest // unpack n iterators and the remaining subrange of a given range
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
std::print("first: {}\nsecond: {}\nrest: {}", first, second, rest);
```
Output:
```
first: 5
second: 4
rest: 3, 2, 1,
```

# Motivation
Problem:

Below is a simple example performing an operation with the first, second, and rest of a range's elements:
```cpp
auto range  = std::vector<int>{1, 2, 3, 4, 5};
auto view   = std::views::reverse(range);
auto first  = std::ranges::begin(view);
auto second = std::ranges::next(first);
auto rest   = std::ranges::subrange{std::ranges::next(second), std::ranges::end(view)};
std::print("first: {}\nsecond: {}\nrest: {}", *first, *second, rest);
```
The above is very inelegant, verbose, and contrived.

Solution:
```cpp
auto range = std::vector{1, 2, 3, 4, 5};
auto [first, second, rest] = range | std::views::reverse | unpack_range::as_elements_with_rest<2>;
std::print("first: {}\nsecond: {}\nrest: {}", first, second, rest);
```
The above are very elegant, ergonomic, and easeful.

# Contents
- as_elements // unpack n elements from a given range
- as_elements_with_rest // unpack n elements and the remaining subrange of a given range
- as_iterators // unpack n iterators from a given range
- as_iterators_with_rest // unpack n iterators and the remaining subrange of a given range
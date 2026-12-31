# ft_containers

From-scratch C++98 re-implementations of standard STL containers and supporting utilities, built as part of the 42/1337 curriculum.

## Implemented Containers
- **`ft::vector`** — dynamic contiguous array with amortized constant push-back and full random-access iterators
- **`ft::stack`** — container adapter built on top of `ft::vector`
- **`ft::map`** — associative key-value container backed by a self-balancing **red-black tree** with bidirectional iterators

## Supporting Utilities
- `ft::iterator_traits`, `ft::reverse_iterator`, `ft::random_access_iterator`
- `ft::enable_if`, `ft::is_integral`, `ft::pair`, `ft::make_pair`
- `ft::equal`, `ft::lexicographical_compare`

## Structure
- `headers/` — container and utility template headers
- `tester/` — test harness comparing behavior and performance against `std::` containers

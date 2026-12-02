# cpp-core: C++ Fundamentals Portfolio

23 small, self-contained C++ programs covering the core of the language: memory management, OOP, templates/STL, file I/O and hand-written data structures. They are built and checked with warnings enabled and AddressSanitizer/UBSan.

Written as coursework for **COIS 2040H (Winter 2025)** at Trent University. I am the sole author. The course outline is in [docs/](docs/).

## What this shows

| Skill | Where to look |
|---|---|
| Manual memory management, RAII, rule-of-three/"delete copy" | [`Employee.cpp`](assignments/assignment5/Employee.cpp), [`Lab6.cpp`](labs/06-linked-lists/Lab6.cpp) |
| Hand-written data structures (sorted singly linked list, doubly linked list) | [`Employee.cpp`](assignments/assignment5/Employee.cpp), [`Lab6.cpp`](labs/06-linked-lists/Lab6.cpp) |
| Classes, encapsulation, constructors, separate `.h`/`.cpp` | [`Rectangle2D`](assignments/assignment4/Rectangle2D.cpp), [`EvenNumber`](assignments/assignment4/EvenNumber.cpp) |
| Inheritance, `virtual`/`override`/`final` | [`labs/07-inheritance`](labs/07-inheritance/main.cpp) |
| Function templates, exceptions | [`labs/08-templates`](labs/08-templates/main.cpp) |
| File and stream I/O, parsing delimited records | [`assignments/assignment2`](assignments/assignment2/), [`Employee.cpp`](assignments/assignment5/Employee.cpp), [`labs/03-file-io`](labs/03-file-io/Lab3.cpp) |
| `std::vector`, arrays, pointers | [`labs/04-arrays`](labs/04-arrays/), [`labs/05-vectors`](labs/05-vectors/Lab5.cpp) |

## Quality, measured

- **23 / 23** programs (about 2,000 lines) build with `-std=c++20 -Wall -Wextra`.
- **0 warnings**, except one deliberate: [`Lab4_2.cpp`](labs/04-arrays/Lab4_2.cpp) reads `str1[-1]` on purpose, to demonstrate out-of-bounds access.
- Ran every program under **AddressSanitizer + UBSan**. That found 3 memory leaks, which I fixed (see below). One leak remains by design: the last lines of `Lab6.cpp` overwrite a node through a pointer to demonstrate aliasing, which orphans 2 nodes (48 bytes).
- Fixed 8 signed/unsigned comparison warnings (`int` vs `size_t` loop counters).

## Repository layout

```
labs/          Weekly labs, one folder per topic (01-io ... 08-templates)
assignments/   Graded assignments, one folder per assignment
docs/          Course outline and assignment test-case sheet (instructor material)
Makefile       Builds every program into build/
.clang-format  Code style (4 spaces, Allman braces)
```

Each folder is independent. Programs that read files (`labs/03-file-io`, `assignments/assignment2`, `assignments/assignment5`) expect to run from their own folder so relative paths like `EmployeeList.txt` resolve.

## Build and run

Requires a C++20 compiler (GCC or Clang) and `make`.

```bash
make                                          # build all 23 programs into build/
make run P=assignments/assignment5/Employee   # run one, from its own folder
make clean
```

Each folder also keeps its original CLion `CMakeLists.txt` where it had one (`labs/06`, `07`, `08`).

### Example output

`assignments/assignment4/Rectangle2D`, given five points, computes their bounding rectangle both by value and via a heap pointer:

```
The bounding rectangle's center (1.5, 2.5), width 5, height 5
(Using Pointer) The bounding rectangle's center (1.5, 2.5), width 5, height 5
```

`assignments/assignment5/Employee` keeps employees in a linked list sorted by salary (descending), loads more from `EmployeeList.txt`, then deletes one by ID:

```
Carol Brown, ID: 555555555, Phone: 613-555-0103, Salary: 91000
Martin Goal-keeper, ID: 777777777, Phone: 888-666-8888, Salary: 86000
Iron Ironman, ID: 444444443, Phone: 828-888-8888, Salary: 73000
...
Employee with ID: 444444444 deleted.
```

## Key technical decisions

- **Sorted insert instead of sort-after.** `EmployeeList::insertEmployee` places each node at its correct position (O(n) per insert), so the list is always ordered and there is no separate sort step.
- **Ownership made explicit.** The list classes own raw `new`-allocated nodes, so each has a destructor that frees them and a deleted copy constructor/assignment to prevent double-frees.
- **Bounding rectangle two ways.** `Rectangle2D.cpp` returns the result both by value and by pointer, to compare stack and heap lifetimes. The pointer version is `delete`d by the caller.
- **Header/source split** for `EvenNumber` and `Rectangle2D`, with include guards, so the class interface is separate from its implementation.
- **Tooling over trust.** Compiler warnings plus sanitizers found real bugs that a normal run did not show.

## My role

Sole author of all code in this repository: implemented each lab and assignment from the course specification, then later reviewed them for warnings and memory safety (the fixes listed above).

## Notes

- Not a library: each file is a standalone program meant to be read and run.
- Licensed under the [MIT License](LICENSE).

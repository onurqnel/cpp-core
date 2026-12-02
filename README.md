# C++ Fundamentals

23 small, self-contained C++ programs covering the core of the language: memory management, OOP, templates/STL, file I/O and hand-written data structures.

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

## My role

Sole author of all code in this repository: implemented each lab and assignment from the course specification, then later reviewed them for warnings and memory safety (the fixes listed above).

## Notes

- Not a library: each file is a standalone program meant to be read and run.
- Licensed under the [MIT License](LICENSE).

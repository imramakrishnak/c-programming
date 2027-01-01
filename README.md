# C Programming

A hands-on learning repository documenting my journey through C programming, from fundamental concepts to advanced language features. The focus is on understanding how C programs work, writing modular and reliable code, and developing practical problem-solving skills through exercises and projects.

## Learning objectives

- Understand C syntax, data types, operators, and control flow.
- Write reusable functions and organize multi-file programs.
- Master arrays, strings, pointers, and dynamic memory allocation.
- Use structures, unions, enumerations, and user-defined types.
- Understand variable scope, lifetime, linkage, and storage duration.
- Work with the C standard library and file handling.
- Develop data structures, algorithms, and robust error-handling techniques.
- Write portable, maintainable, and testable C programs.

## Learning roadmap

| Module | Topics | Practical exercises |
| --- | --- | --- |
| 01 | Program structure, variables, constants, data types, input/output | Hello World, arithmetic operations |
| 02 | Arithmetic, logical, relational, bitwise operators, type conversions | Calculator, bit manipulation |
| 03 | Conditions, switch statements, loops | Number patterns, prime numbers |
| 04 | Functions, parameters, return values, recursion | Mathematical function library |
| 05 | Arrays and multidimensional arrays | Searching, sorting, matrix operations |
| 06 | Strings and the standard string library | String manipulation utilities |
| 07 | Pointers, pointer arithmetic, pointers to arrays | Pointer-based array operations |
| 08 | Structures, unions, enums, typedef | Student or subscriber record management |
| 09 | Dynamic memory allocation and ownership | Dynamically sized collections |
| 10 | Scope, storage duration, linkage, qualifiers | Modular variable and function experiments |
| 11 | Header files, preprocessing, macros, multi-file programs | Reusable arithmetic library |
| 12 | File handling, formatted I/O, error handling | File-based record management |
| 13 | Function pointers, callbacks, command-line arguments | Extensible command-line calculator |
| 14 | Linked lists, stacks, queues, trees, hash tables | Data structure library |
| 15 | Searching, sorting, complexity, testing and defensive coding | Algorithm implementations |
| 16 | Advanced C, portability, undefined behavior, integration | Final C programming project |

## Proposed repository structure

```text
C-Programming/
├── README.md
├── 01-Basics/
├── 02-Operators/
├── 03-Control-Flow/
├── 04-Functions/
├── 05-Arrays/
├── 06-Strings/
├── 07-Pointers/
├── 08-Structures-Unions-Enums/
├── 09-Dynamic-Memory/
├── 10-Scope-and-Storage/
├── 11-Modular-Programming/
├── 12-File-Handling/
├── 13-Function-Pointers/
├── 14-Data-Structures/
├── 15-Algorithms-and-Testing/
└── 16-Advanced-C/
```

Directories and examples will be added as lessons are completed. Each module will include source code, concept explanations, practical exercises, build instructions, and verification steps.

## Development environment

- Linux Mint or another Linux distribution
- GCC (C17 as the default language standard)
- GNU Make for multi-file examples when needed
- Vim, Emacs, or Visual Studio Code

On Debian/Ubuntu-based distributions:

```bash
sudo apt update
sudo apt install build-essential
gcc --version
```

## Getting started

Create a file named `main.c`:

```c
#include <stdio.h>

int main(void)
{
    int a = 10;
    int b = 20;
    int sum = a + b;

    printf("Sum = %d\n", sum);

    return 0;
}
```

Compile the program:

```bash
gcc -std=c17 -Wall -Wextra -pedantic main.c -o main
```

Run:

```bash
./main
```

Expected output:

```text
Sum = 30
```

## Practice projects

- [ ] Arithmetic and scientific calculator
- [ ] String manipulation library
- [ ] Student or telecom subscriber record manager
- [ ] File-based address book
- [ ] Generic data structure library
- [ ] Command-line application with modular components

## Learning progress

- [ ] C fundamentals and control flow
- [ ] Functions, recursion, arrays, and strings
- [ ] Pointers and memory management
- [ ] Structures, unions, and enumerations
- [ ] Modular programming and preprocessing
- [ ] File handling and the C standard library
- [ ] Function pointers and advanced C
- [ ] Data structures and algorithms
- [ ] Final project

## References

- Brian W. Kernighan and Dennis M. Ritchie — *The C Programming Language*, 2nd edition
- K. N. King — *C Programming: A Modern Approach*, 2nd edition
- Stephen G. Kochan — *Programming in C*
- [C language reference](https://en.cppreference.com/w/c.html)

## License and disclaimer

- [CC BY 4.0](LICENSE) — original documentation, explanatory notes and diagrams.
- [MIT License](LICENSE-CODE) — independently developed source code, scripts and examples.
- [Disclaimer and licensing scope](DISCLAIMER.md) — independent personal work; provided as-is; verify before use; third-party rights and existing licenses remain intact.

## Author

**Ramakrishna Kommineni** — [GitHub](https://github.com/imramakrishnak)

This repository is maintained as part of my independent learning and practical exploration of the C programming language.

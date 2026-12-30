# C Programming & Linux Systems Development

A hands-on learning repository covering C programming, GNU build tools, operating system fundamentals, Linux system programming, kernel internals, and device driver development.

The objective is to understand the complete journey from C source code to machine instructions, system calls, the Linux kernel, and hardware — with practical experiments, debugging, and reproducible builds.

## Learning objectives

- Develop robust, modular C applications.
- Understand preprocessing, compilation, assembly, linking, and the ELF format.
- Automate builds using GNU Make and debug programs using GDB.
- Understand computer architecture, memory management, processes, threads, and synchronization.
- Develop Linux applications using POSIX APIs and system calls.
- Build and debug Linux kernel modules and device drivers.
- Apply systems programming to networking, telecom, and performance optimization.

## Course roadmap

The planned curriculum spans 32 weeks. Labs will be added progressively.

| Phase | Weeks | Topics | Practical milestones |
| --- | --- | --- | --- |
| 1 | 1–4 | C fundamentals, functions, arrays, pointers, structures, dynamic memory | Calculator, string library, subscriber database |
| 2 | 5–8 | GCC, Make, GDB, ELF, libraries, symbols, debugging | Multi-file project, static/shared libraries, crash analysis |
| 3 | 9–11 | CPU architecture, assembly, cache, MMU, buses, interrupts, DMA, NUMA | Assembly inspection and memory benchmarks |
| 4 | 12–16 | OS architecture, processes, scheduling, threads, virtual memory, filesystems | Process, thread, and memory experiments |
| 5 | 17–20 | Linux system calls, IPC, signals, sockets, synchronization, epoll | Mini shell, thread pool, network server |
| 6 | 21–25 | Kernel source, Kbuild, modules, memory, workqueues, procfs, sysfs, tracing | Kernel modules and monitoring |
| 7 | 26–30 | Linux device model, character drivers, ioctl, interrupts, PCI, USB, network drivers | Virtual character and network devices |
| 8 | 31–32+ | Performance, NUMA, networking, CPU-based AI workloads | Systems performance project |

## Proposed repository structure

```text
.
├── README.md
├── 01-c-programming/
├── 02-gcc-make-gdb-elf/
├── 03-computer-architecture/
├── 04-operating-systems/
├── 05-linux-system-programming/
├── 06-linux-kernel-programming/
├── 07-linux-device-drivers/
└── 08-advanced-projects/
```

Each completed lab should contain its own source code, Makefile where applicable, and README with the following:

- Learning objectives and underlying concepts
- Source code and implementation notes
- Build and execution instructions
- Debugging and verification commands
- Expected observations, exercises, and lessons learned

The structure above is a plan; directories and examples will be created as the course progresses.

## Development environment

The primary target environment is Linux Mint (or another Debian/Ubuntu-based Linux distribution), using GCC and GNU tools.

Install user-space development tools:

```bash
sudo apt update
sudo apt install build-essential gdb binutils valgrind strace \
    ltrace git manpages-dev
```

Verify the environment:

```bash
gcc --version
make --version
gdb --version
ld --version
readelf --version
uname -r
```

Kernel labs will use a dedicated virtual machine with snapshots and kernel headers matching its running kernel. Do not load experimental modules or test driver changes on a production system.

## Getting started — Lesson 1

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

Compile and execute:

```bash
gcc -std=c17 -Wall -Wextra -g -O0 main.c -o main
./main
```

Expected output:

```text
Sum = 30
```

### Explore the compilation stages

```bash
gcc -E main.c -o main.i
gcc -S -g -O0 main.i -o main.s
gcc -c main.s -o main.o
gcc main.o -o main
```

| File | Purpose |
| --- | --- |
| `main.c` | C source code |
| `main.i` | Preprocessed source |
| `main.s` | Assembly source |
| `main.o` | Relocatable object file |
| `main` | Executable |

Examine the executable and object file:

```bash
file main main.o
readelf -h main
nm main.o
objdump -d main
```

### Build using Make

Create a file named `Makefile`:

```makefile
CC = gcc
CFLAGS = -std=c17 -Wall -Wextra -g -O0

.PHONY: all clean

all: main

main: main.o
	$(CC) $(LDFLAGS) -o $@ $^ $(LDLIBS)

main.o: main.c
	$(CC) $(CPPFLAGS) $(CFLAGS) -c $< -o $@

clean:
	rm -f main main.o main.i main.s
```

Recipe lines must begin with a tab.

```bash
make clean
make
./main
```

### Debug with GDB

```bash
gdb ./main
```

At the GDB prompt:

```text
break main
run
next
next
next
print a
print b
print sum
continue
quit
```

### Observe Linux system calls

```bash
strace -e trace=execve,write,exit_group ./main
```

This introduces the relationship between a C application, the C standard library, and the Linux system call interface.

## Learning progress

- [ ] Phase 1 — C fundamentals
- [ ] Phase 2 — GCC, Make, GDB and ELF
- [ ] Phase 3 — Computer architecture
- [ ] Phase 4 — Operating system concepts
- [ ] Phase 5 — Linux system programming
- [ ] Phase 6 — Linux kernel programming
- [ ] Phase 7 — Linux device drivers
- [ ] Phase 8 — Advanced projects

## References

### Books

- Kernighan and Ritchie — *The C Programming Language*, 2nd edition
- K. N. King — *C Programming: A Modern Approach*, 2nd edition
- Bryant and O'Hallaron — *Computer Systems: A Programmer's Perspective*
- Arpaci-Dusseau and Arpaci-Dusseau — *Operating Systems: Three Easy Pieces*
- Michael Kerrisk — *The Linux Programming Interface*
- Robert Love — *Linux Kernel Development*, 3rd edition

### Documentation

- [GCC documentation](https://gcc.gnu.org/onlinedocs/)
- [GNU Make manual](https://www.gnu.org/software/make/manual/)
- [GDB documentation](https://sourceware.org/gdb/documentation/)
- [Linux man-pages](https://man7.org/linux/man-pages/)
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux kernel documentation](https://docs.kernel.org/)

Kernel APIs evolve. Older books are useful for fundamentals, but driver examples must be checked against the target kernel version and its documentation.

## Author

**Ramakrishna Kommineni** — [GitHub](https://github.com/imramakrishnak)

This repository documents an independent, practical learning journey in C and Linux systems engineering. Examples are intended for personal educational use.

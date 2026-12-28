# Monty interpreter

An interpreter in C for Monty bytecode, a small language in which every instruction works on a stack or a queue.

Built for the ALX Software Engineering programme.

> **Status: unfinished.** The project does not compile yet. See [What is missing](#what-is-missing).

## The language

A Monty file has one instruction per line:

```text
push 1
push 2
add
pall
```

This program should print `3`: it pushes two numbers, replaces them with their sum and prints the stack.

| Instruction | Does | Code |
| --- | --- | --- |
| `push <int>` | Adds a number | Written, with an error |
| `pall` | Prints every value | Written, with an error |
| `add` | Adds the top two values | Written |
| `nop` | Does nothing | Written |
| `stack`, `queue` | Switches between last-in first-out and first-in first-out | Partly written |
| `pint`, `pop`, `swap` | Prints, removes or swaps the top values | Planned |
| `sub`, `div`, `mul`, `mod` | Arithmetic on the top two values | Planned |
| `pchar`, `pstr`, `rotl`, `rotr` | Prints as text, and rotates the stack | Planned |

## Design

1. `open_file` opens the file and `read_file` reads it line by line.
2. `parse_line` splits each line into an instruction and its value.
3. `find_func` looks the instruction up in a table of function pointers.
4. The function changes a doubly linked list, which serves as both stack and queue.
5. Errors go to standard error with the line number, and the program exits.

| File | Contents |
| --- | --- |
| `monty.h` | Types and prototypes |
| `file.c`, `file_op.c` | Reading, parsing and looking up instructions |
| `push.c`, `pall.c`, `add.c`, `nop.c`, `stack.c` | Instructions |
| `err.c` | Error messages |
| `free_stack.c` | Frees the list |

## What is missing

The files follow two different designs that have not been joined.

- [ ] A `main` function
- [ ] The global variable `cv`, which holds the current file and value
- [ ] One set of function names: the table expects `add_nodes`, but the function is `add_s`
- [ ] The planned instructions
- [ ] Syntax errors in `pall.c` and `err.c`
- [ ] In `push.c`, missing braces that make every `push` end with an error

## Author

[Marwan Mostafa](https://github.com/Marwan-Mostafa)

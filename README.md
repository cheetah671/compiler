# HPL (Hand Programming Language) Compiler

HPL is a small compiler for a Brainfuck-like esoteric language that uses hand emojis as instructions. It compiles `.hand` source files into x86_64 Linux assembly, and by default assembles and links them into native executables.

This project is implemented in C++20 and targets Linux x86_64.

## Features

- Emoji-based source language with 7 core instructions.
- Lexer that parses UTF-8 emoji into tokens.
- Simple optimizer that accumulates repeated operations (for example, `👆👆👆` becomes a single `+3` operation in generated assembly).
- Assembly code generator with loop labels and print routines.
- Two output modes: native executable (default) and assembly-only (`--asm`).
- Output can be ASCII (default) or decimal (`--decimal`).

## Language Reference

The compiler recognizes the following emoji instructions:

| Emoji | Meaning | Token |
|---|---|---|
| 👉 | Move pointer right | `NEXT` |
| 👈 | Move pointer left | `PREV` |
| 👆 | Increment current cell | `INC` |
| 👇 | Decrement current cell | `DEC` |
| 🤜 | Loop begin (`while current_cell != 0`) | `LOOP` |
| 🤛 | Loop end | `END` |
| 👊 | Print current cell | `SHOW` |

Any other character is treated as comment/noise and ignored by default.

## Semantics

The language behaves like a Brainfuck-style tape machine:

- Memory is an array of byte-sized cells in `.bss` (`resb <memory_size>`).
- Pointer starts at cell `0`.
- Cell arithmetic is byte-sized (wraparound behavior follows byte writes in generated assembly).
- `🤜 ... 🤛` loops while current cell is non-zero.
- `👊` prints ASCII by default, or unsigned decimal with `--decimal`.

## Repository Structure

```
compiler/
	CMakeLists.txt
	include/
		lexer.h       # Token definitions and lexer interface
		compiler.h    # Compiler interface and optimization API
		chunk.h       # Assembly templates and chunk generator
		tools.h       # File I/O and linker helpers
	src/
		main.cc       # CLI entry point
		lexer.cc      # UTF-8 emoji lexer
		compiler.cc   # Token optimization + code generation flow
		chunk.cc      # Assembly text generation implementation
		tools.cc      # Read/write files and invoke nasm+gcc
	examples/
		hello_world.hand
		comments.hand
		abc.hand
```

## How It Works

Compilation pipeline:

1. Read `.hand` file contents.
2. Lex UTF-8 emoji into tokens (`Lexer`).
3. Optimize token stream by accumulating consecutive compatible operations (`Compiler::Optimize_`).
4. Generate assembly chunks (`ChunkGenerator`).
5. Write assembly to output file (`--asm`) or generate a temporary assembly file and run `nasm` + `gcc` to produce an executable.

## Requirements

Mandatory:

- Linux x86_64
- C++20 compiler (for `std::format`)
- `nasm`
- `gcc`

Optional:

- `cmake` (for CMake build flow)

## Build

### Option 1: CMake

```bash
cmake -S . -B build
cmake --build build
```

Executable path:

```bash
./build/hpl
```

### Option 2: Manual g++ Build

```bash
g++ -std=c++20 src/main.cc src/lexer.cc src/chunk.cc src/compiler.cc src/tools.cc -Iinclude -Ilib -o hpl
```

Executable path:

```bash
./hpl
```

## Usage

```bash
hpl [--help] [--version] [--decimal] [--asm] [--memory VAR] [--output VAR] input_file
```

Arguments and options:

- `input_file`: `.hand` source file to compile (required)
- `--decimal`: print cells as decimal integers instead of ASCII
- `--asm`: emit assembly file only (no linking)
- `--memory <int>`: number of tape cells (default: `3000`)
- `-o, --output <path>`: output filename (default: `a.out`)

## Quick Start

Compile and run Hello World:

```bash
./hpl examples/hello_world.hand -o hello_out
./hello_out
```

Expected output:

```text
Hello World!
```

Compile decimal-output sample:

```bash
./hpl examples/comments.hand --decimal -o comments_out
./comments_out
```

Expected output:

```text
27
```

Print alphabet sample:

```bash
./hpl examples/abc.hand -o abc_out
./abc_out
```

Expected output:

```text
abcdefghijklmnopqrstuvwxyz
```

Generate assembly only:

```bash
./hpl examples/comments.hand --asm -o comments.s
```

Assemble and link manually:

```bash
nasm -felf64 comments.s -o comments.o
gcc -no-pie -nostartfiles comments.o -o comments_exec
./comments_exec
```

## Errors and Diagnostics

The compiler exits with an error for malformed loop structure:

- `Loop end without open the loop`
- `Loop <N> not closed`

File opening failures also terminate with an error message.

## Notes and Limitations

- Designed for Linux x86_64 output.
- No bounds checking is performed on the memory pointer.
- The linker step is executed via `std::system(...)` in `LinkProgram`.
- Temporary files (`temp.s`, `temp.o`) are used in non-`--asm` mode.


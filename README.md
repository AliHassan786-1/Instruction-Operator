# C Operators & Practice Notes (`index_3.c`)

A C practice file containing commented-out exercises covering operators, divisibility checks, logical expressions, and homework prompts.

## Project Structure

- `index_3.c` — Source file with practice snippets and comments (currently returns `0` without running the commented blocks).

## Topics Covered

- Arithmetic and bitwise XOR (`^`) syntax notes (note: `^` is bitwise XOR in C, not exponentiation)
- Divisibility by `2` using modulo (`x % 2 == 0`)
- Logical operators (`&&` and `||`) and range checks (`x > 9 && x < 100`)
- Homework prompts:
  1. Average of 3 numbers
  2. Check whether a given character is a digit
  3. Find the smallest number

## Prerequisites

- A C compiler (such as `gcc` / MinGW-w64)

## Build & Run

### Linux / macOS

```bash
gcc -Wall -Wextra -o index_3 index_3.c
./index_3
```

### Windows (MinGW / GCC)

```powershell
gcc -Wall -Wextra -o index_3.exe index_3.c
.\index_3.exe
```

## GitHub Note

Keep compiled `.exe` binaries out of the repository by adding a `.gitignore` file:

```gitignore
*.exe
*.o
*.out
```

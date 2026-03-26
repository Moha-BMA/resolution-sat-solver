# Resolution SAT Solver

An educational SAT solver written in C for a logic course project. The application uses resolution by refutation on CNF formulas, provides a native Win32 GUI, and includes a collection of DIMACS `.cnf` test files for experimentation.

## Overview

The solver reads a propositional formula in DIMACS CNF format, builds an internal clause database, and tries to determine whether the formula is satisfiable.

The implementation combines classical resolution with several practical optimizations present in the source code:

- Unit propagation
- Clause hashing to avoid duplicates
- Literal indexing for faster clause lookup
- Basic subsumption elimination
- Variable selection heuristics for resolution
- Clause cleanup and memory-pressure checks
- Progress and status updates in the GUI

## Repository Structure

```text
.
|-- README.md
|-- Readme.txt
|-- Resolver.exe
`-- files
    |-- main.c
    `-- cnf files/
```

- `files/main.c`: main source file containing the GUI and solving logic
- `files/cnf files/`: sample satisfiable and unsatisfiable DIMACS CNF instances
- `Resolver.exe`: prebuilt Windows executable included with the project

## Features

- Native Windows GUI built with the Win32 API
- Load CNF files with a file browser
- Solve SAT instances by logical resolution by refutation
- Show progress, status messages, and final solver output
- Run on a wide range of prepared benchmark files

## Build

This project is Windows-specific because it depends on `windows.h`, `commdlg.h`, and `commctrl.h`.

### MinGW GCC

```bash
gcc files/main.c -o Resolver.exe -lcomctl32 -lcomdlg32
```

### MSVC

Compile `files/main.c` as a Windows application and link against:

- `comctl32.lib`
- `comdlg32.lib`

## Run

1. Launch `Resolver.exe`.
2. Click `Browse` and select a DIMACS CNF file from `files/cnf files/` or another compatible file.
3. Click `Solve`.
4. Read the result and performance statistics in the output panel.

## Input Format

The solver expects DIMACS CNF input such as:

```text
c Example CNF file
p cnf 3 2
1 -2 0
2 3 0
```

Comment lines beginning with `c` are ignored, and each clause must end with `0`.

## Important Notes

- This is a course project intended for learning and experimentation.
- The solver uses heuristic cutoffs for large instances.
- In some timeout or memory-pressure scenarios, the program returns a result interpreted in the code as "likely satisfiable" rather than proving satisfiability in the fully exhaustive sense.
- Because of the GUI dependency, the project is intended to be built and run on Windows.

## Authors

Created by Bouteldja, Zitouni, and Sahraoui for educational purposes.

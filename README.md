# Logical Resolution by Refutation SAT Solver

An educational C program to solve the Boolean Satisfiability Problem (SAT) using logical resolution by refutation. It features a native Windows Graphical User Interface (GUI) and parses CNF (Conjunctive Normal Form) formatted files.

## Authors
Created by Bouteldja, Zitouni, and Sahraoui for educational purposes.

## Features
- **Native Windows GUI**: Includes a user-friendly interface with progress bars and status updates.
- **CNF Parsing**: Capable of reading `.cnf` problem files.
- **Advanced Optimizations**:
  - Unit Propagation
  - Subsumption Elimination
  - Fast Satisfiability Checking
  - Priority Queues for clause selection
  - Garbage collection for memory management
- **Generous Limits**: Supports millions of literals and clauses to handle complex logic tests.

## Source Code
The main logic is implemented in `files/main.c`. Sample CNF files for testing (including satisfiable and unsatisfiable cases, horn clauses, and pigeonhole problems) are located in the `files/cnf files/` directory.

## Compilation and Execution
This project utilizes the Windows API (`windows.h`, `commdlg.h`, `commctrl.h`). It requires a C compiler targeting the Windows environment (such as MinGW or MSVC).

Example using MinGW `gcc`:
```sh
gcc main.c -o SATSolver.exe -lcomctl32 -lcomdlg32
```

Once compiled, run `SATSolver.exe`, use the "Browse" button to load a `.cnf` file, and see the results!

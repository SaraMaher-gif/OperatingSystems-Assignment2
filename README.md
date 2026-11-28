# Operating Systems Assignment 2

## Description

This assignment is part of the Operating Systems . It focuses on basic process management and C programming using Linux and GCC.

The assignment includes examples of creating processes, managing running processes, compiling C programs, linking multiple source files, and checking shared libraries.

## Topics Covered

- Process creation using `fork()`.
- Running processes in the background.
- Listing and managing processes.
- Stopping and continuing processes.
- Compiling and linking multiple C files.
- Understanding the role of the Linker and Loader.
- Checking shared libraries using `ldd`.

## Requirements

- GCC compiler.
- Make utility.

## Usage

### 1. Compile the Programs

The Makefile contains the commands needed to compile all the C programs. Run the following command in the assignment directory:

```bash
make
```

This creates three executable programs:

- `process_creation`
- `output_program`
- `simple_program`

### 2. Run the Programs

**Exercise 1 – Process Creation**

```bash
./process_creation
```

Creates a child process using `fork()` and displays the process IDs of the parent and child.

**Exercise 5 – Linking Multiple Files**

```bash
./output_program
```

Calls the `hello()` function defined in `file1.c` from `file2.c` and displays a message.

**Exercise 6 – Simple C Program**

```bash
./simple_program
```

Runs a simple program that prints a message to the terminal.

### 3. Check Shared Libraries

For Exercise 6, use the following command to display the shared libraries required by the program:

```bash
ldd simple_program
```

### 4. Process Management

Exercises 2, 3, and 4 use Linux commands to manage processes:

- `sleep 300 &` – Runs a process in the background.
- `jobs` – Lists background jobs.
- `ps aux` – Displays running processes.
- `kill PID` – Terminates a process.
- `kill -STOP PID` – Stops a process.
- `kill -CONT PID` – Resumes a stopped process.

## Assignment Files

| File                   | Description                                                           |
| ---------------------- | --------------------------------------------------------------------- |
| `process_creation.c`   | Demonstrates process creation using `fork()`.                         |
| `file1.c`              | Contains the `hello()` function.                                      |
| `file2.c`              | Calls the function defined in `file1.c`.                              |
| `simple_program.c`     | Contains a simple C program.                                          |
| `Makefile`             | Compiles the C programs.                                              |
| `code_explanation.txt` | Contains explanations of the exercises, Linker, Loader, and Makefile. |
| `LICENSE`              | Contains the MIT License.                                             |

## Screenshots

Screenshots are included to show the compilation and execution of the C programs, as well as the process management commands used in the exercises.

## Contributing

This assignment was completed for learning purposes. Suggestions and improvements are welcome.

## Author

Sara Mohamed Maher

## License

This assignment is licensed under the MIT License.

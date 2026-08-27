# Experiment 2 — Virtual Machine – C Compiler

## AIM
Install a C compiler in the virtual machine created using a virtual box and execute Simple Programs.

## OBJECTIVE
Demonstrate how to provision a virtualized environment with a C compiler (gcc) and develop, compile, and execute a basic C program inside the guest operating system.

## REQUIREMENTS
- **Host Software:** VMware Player / VirtualBox
- **Guest OS:** CorePlus (Tiny Core Linux)
- **Compiler:** `compiletc` extension (GCC and libraries)
- **Programming Language:** C

## THEORY
Cloud environments often require developers to set up specific toolchains in isolated virtual machines or containers. By installing a C compiler inside a minimalistic Linux distribution running on a hypervisor, one can simulate the provisioning of a development environment in an Infrastructure as a Service (IaaS) model.

## ALGORITHM
1. Start.
2. Launch the hypervisor (VMware Workstation/Player).
3. Power on the Virtual Machine (CorePlus).
4. Open the terminal in the Guest OS.
5. Install the C compiler toolchain using the package manager.
6. Open a text editor and write a C program.
7. Save the program with a `.c` extension.
8. Compile the C program using the `cc` command.
9. Execute the compiled binary and verify the output.
10. Stop.

## PROCEDURE

1. Install the VMware player and host the Virtual Machine (CorePlus).
2. Open the VMware workstation and power on the virtual machine.
3. After loading the Guest Operating System, open the terminal and type the command to download and install the compiler library:
   ```bash
   tce-load -wi compiletc
   ```
4. After downloading and installing all the libraries and `gcc`, it will return to the prompt.
5. Open the Terminal and type the command to open the editor:
   ```bash
   sudo editor
   ```
6. Type the C program to check for a leap year and save it with a `.c` extension (e.g., `demo.c`).
7. After completing the program, exit from the editor with the `CTRL+Q` command. Control will return to the terminal window.
8. Compile the C program with the command:
   ```bash
   cc demo.c
   ```
9. For output, execute the compiled program:
   ```bash
   ./a.out
   ```

## SAMPLE INPUT
```
Enter the Year
1991
```

## SAMPLE OUTPUT
```
1991 is not a Leap Year
```

## RESULT
Thus the C compiler is installed in the virtual machine created using a virtual box and simple programs are executed successfully.

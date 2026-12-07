# Cross-Compilation and Dynamic Linking

## 1. Objective

Cross-compile C applications on an x86_64 Ubuntu host for an AArch64 target platform. The exercises cover:

- Cross-compiling C source code for ARM64.
- Understanding ELF executables and program headers.
- Configuring linker page-size alignment for a 16 KB target environment.
- Creating and linking against a custom shared library (`.so`).
- Inspecting dynamic dependencies and symbol resolution.
- Deploying and executing cross-compiled applications on a Raspberry Pi 5.

## 2. Build Environment

| Component | Configuration |
|---|---|
| Host | Ubuntu Linux (x86_64) |
| Target | ARM64 (AArch64) |
| Target hardware | Raspberry Pi 5 |
| Toolchain | AArch64 Buildroot GNU Toolchain |
| Compiler | `aarch64-buildroot-linux-gnu-gcc` |
| Binary inspection | `file`, `readelf`, `objdump` |

## 3. Basic Cross-Compilation

The first exercise demonstrates compiling a standalone C application using the provided Makefile.

```bash
make SRC=hello_pi.c TARGET=hello_pi
```

The `SRC` argument specifies the source file, while `TARGET` specifies the output executable.

### Linker Configuration

The following linker option specifies a maximum page-size alignment of 16 KB:

```bash
-Wl,-z,max-page-size=16384
```

This is important for compatibility with the Raspberry Pi 5 environment, which uses 16 KB memory pages.

### Verify the Executable

```bash
file hello_pi
readelf -h hello_pi
readelf -lW hello_pi
```

The resulting executable should identify as an ELF 64-bit AArch64 binary.

Inspect the program headers to examine the LOAD segment alignment.

```bash
readelf -lW hello_pi
```

Look at the `Align` column for the LOAD segments. An alignment of `0x4000` corresponds to 16 KB.

### Clean Build Artifacts

```bash
make SRC=hello_pi.c TARGET=hello_pi clean
```

## 4. Dynamic Shared Library

The second exercise demonstrates how to build a C application that uses a custom shared library.

### Project Structure

```text
hello-shared/
├── Makefile
├── main.c
├── message.c
├── message.h
├── main.o
├── message.o
├── hello
└── libmessage.so
```

### Source Files

**message.h** declares the function exported by the shared library.

```c
#ifndef MESSAGE_H
#define MESSAGE_H

void print_message(void);

#endif
```

**message.c** implements the function.

```c
#include <stdio.h>
#include "message.h"

void print_message(void)
{
    puts("Hello from a shared library!");
}
```

**main.c** calls the function provided by the shared library.

```c
#include "message.h"

int main(void)
{
    print_message();

    return 0;
}
```

### Building the Shared Library

The shared library is compiled using Position Independent Code (PIC).

```bash
aarch64-buildroot-linux-gnu-gcc \
    -Wall -Wextra -fPIC -c message.c -o message.o
```

The `-fPIC` option generates code suitable for loading at different memory addresses.

Create the shared library:

```bash
aarch64-buildroot-linux-gnu-gcc \
    -shared -Wl,-z,max-page-size=16384 \
    -o libmessage.so message.o
```

The `-shared` option instructs the linker to generate a shared object.

### Linking the Application

Compile the application separately:

```bash
aarch64-buildroot-linux-gnu-gcc \
    -Wall -Wextra -c main.c -o main.o
```

Link it against the custom shared library:

```bash
aarch64-buildroot-linux-gnu-gcc \
    -Wl,-z,max-page-size=16384 \
    -o hello main.o -L. -lmessage \
    -Wl,-rpath,'$ORIGIN'
```

Explanation:

- `-L.` searches the current directory for libraries during linking.
- `-lmessage` links against `libmessage.so`.
- `-Wl,-rpath,'$ORIGIN'` embeds a runtime library search path.
- `$ORIGIN` refers to the directory containing the executable.

The linker flag ensures the executable can locate `libmessage.so` alongside itself at runtime.

## 5. ELF Inspection

The following commands help inspect the generated executable and shared library.

### Identify Binary Architecture

```bash
file hello
file libmessage.so
```

Both should identify as 64-bit AArch64 ELF files.

### Inspect ELF Header

```bash
readelf -h hello
```

This displays information such as:

- ELF class and data encoding.
- Object file type.
- Target architecture.
- Entry point address.

A dynamically linked PIE executable may report its ELF type as `DYN`.

### Inspect Program Headers

```bash
readelf -lW hello
readelf -lW libmessage.so
```

Program headers describe the segments used when loading an ELF file into memory.

Inspect the `LOAD` segments and their alignment values. With the 16 KB linker configuration, the relevant segment alignment should be `0x4000`.

### Inspect Dynamic Dependencies

```bash
readelf -d hello
```

Look for the `NEEDED` entries:

```text
Shared library: [libmessage.so]
Shared library: [libc.so.6]
```

These entries identify the shared libraries required by the executable.

### Inspect Runtime Library Search Path

```bash
readelf -d hello | grep -E 'RPATH|RUNPATH'
```

Expected:

```text
Library runpath: [$ORIGIN]
```

### Inspect Symbol Resolution

Check the executable:

```bash
readelf -Ws hello | grep print_message
```

Check the shared library:

```bash
readelf -Ws libmessage.so | grep print_message
```

The executable should show `print_message` as undefined (`UND`), while the shared library should show it as a defined function.

This demonstrates how the dynamic linker resolves external function references at runtime.

## 6. Deploying to Raspberry Pi 5

Transfer both the executable and custom shared library to the target:

```bash
scp hello libmessage.so kimu@raspberrypi:~/
```

Connect to the Raspberry Pi:

```bash
ssh kimu@raspberrypi
```

Execute the application:

```bash
./hello
```

Expected output:

```text
Hello from a shared library!
```

The executable requires `libmessage.so` at runtime. Because the executable contains `$ORIGIN` in its RUNPATH, the dynamic loader searches for the library in the executable's directory.

Standard system libraries, such as `libc.so.6`, are normally provided by the target operating system.

## 7. Understanding the Dynamic Loading Process

When `./hello` is executed:

1. The Linux kernel recognises the ELF executable and starts its execution.
2. The ELF interpreter (dynamic loader) is invoked.
3. The dynamic loader reads the executable's shared-library dependencies.
4. It searches for `libmessage.so` using the embedded RUNPATH.
5. The loader maps the shared library into memory and resolves the required symbols.
6. Execution proceeds into `main()`, which calls `print_message()`.

This demonstrates the difference between linking an application and loading its dependencies at runtime.

## 8. Key Concepts Learned

| Concept | Purpose |
|---|---|
| Cross-compilation | Building software for a different CPU architecture |
| ELF | Executable and Linkable Format |
| `readelf` | Inspecting ELF headers, segments, symbols and dependencies |
| `-fPIC` | Generating position-independent code |
| `-shared` | Creating a shared library |
| `-L` | Specifying library search directories during linking |
| `-l` | Linking against a library |
| `RUNPATH` | Defining runtime library search locations |
| `$ORIGIN` | Referring to the executable's directory |
| `max-page-size=16384` | Configuring maximum ELF segment alignment to 16 KB |

## 9. Conclusion

These exercises demonstrate the cross-compilation workflow from building AArch64 executables on an x86_64 host to deploying and executing them on a Raspberry Pi 5.

They also introduce ELF inspection, linker configuration, shared-library creation, dynamic dependencies and runtime symbol resolution.

The practical work provides a foundation for understanding how applications are built, linked, loaded and executed in an Embedded Linux environment.
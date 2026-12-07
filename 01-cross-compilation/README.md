# AArch64 Cross-Compilation and Dynamic Linking

## Objective

Cross-compile C applications on an x86_64 Ubuntu host for an AArch64 target (Raspberry Pi 5), configure ELF alignment for a 16 KB page-size environment, and build applications using custom shared libraries.

## Build Environment

- **Host:** Ubuntu Linux (x86_64)
- **Target:** Raspberry Pi 5 (AArch64)
- **Toolchain:** AArch64 Buildroot GNU Toolchain
- **Compiler:** `aarch64-buildroot-linux-gnu-gcc`

## 1. Basic Cross-Compilation

Compile a C application using the provided Makefile:

```bash
make SRC=hello_pi.c TARGET=hello_pi
```

Configure 16 KB ELF segment alignment using:

```bash
-Wl,-z,max-page-size=16384
```

Verify the generated executable:

```bash
file hello_pi
readelf -h hello_pi
readelf -lW hello_pi
```

Inspect the `LOAD` segment alignment (`0x4000` represents 16 KB).

## 2. Dynamic Shared Library

Project structure:

```text
hello-shared/
├── Makefile
├── main.c
├── message.c
└── message.h
```

The application calls `print_message()`, implemented in `message.c` and declared in `message.h`.

Build the shared library and executable using the Makefile:

```bash
make clean
make
```

Important compiler and linker options:

- `-fPIC`: Generates position-independent code.
- `-shared`: Creates a shared library (`libmessage.so`).
- `-L.` and `-lmessage`: Link the application against the library.
- `-Wl,-rpath,'$ORIGIN'`: Allows the runtime loader to find the library alongside the executable.
- `-Wl,-z,max-page-size=16384`: Configures 16 KB maximum ELF segment alignment.

## 3. ELF Inspection

```bash
file hello libmessage.so
readelf -h hello
readelf -lW hello
readelf -d hello
readelf -Ws hello | grep print_message
readelf -Ws libmessage.so | grep print_message
```

These commands inspect the ELF architecture, headers, program segments, dynamic dependencies and symbol definitions.

## 4. Deployment to Raspberry Pi 5

Transfer the executable and custom shared library:

```bash
scp hello libmessage.so kimu@raspberrypi:~/
```

Run on the Raspberry Pi:

```bash
./hello
```

Expected output:

```text
Hello from a shared library!
```

The executable requires `libmessage.so` at runtime. Its `$ORIGIN` RUNPATH allows the dynamic loader to locate the library in the executable's directory.

Verify the target's actual memory page size:

```bash
getconf PAGE_SIZE
```

## Key Concepts

- Cross-compilation and AArch64 toolchains.
- ELF headers, program headers and segment alignment.
- Static versus dynamic linking.
- Position-independent code and shared libraries.
- Dynamic dependencies, RUNPATH and runtime symbol resolution.
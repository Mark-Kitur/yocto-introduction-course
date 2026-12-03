# Cross-Compilation

## Objective

Cross-compile a C application on an x86_64 Ubuntu host for an AArch64 target platform.

## Build Environment

- **Host:** Ubuntu Linux (x86_64)
- **Target:** ARM64 (AArch64)
- **Toolchain:** AArch64 Buildroot GNU Toolchain
- **Compiler:** `aarch64-buildroot-linux-gnu-gcc`

## Compilation

The provided Makefile accepts the source file and output executable as arguments.

```bash
make SRC=hello_pi.c TARGET=hello_pi
```

## Linker Configuration

The linker flag below specifies a maximum page-size alignment of 16 KB:

```bash
-Wl,-z,max-page-size=16384
```

This was used to ensure compatibility with the Raspberry Pi 5's 16 KB memory page-size environment.

## Verify the Executable

```bash
file hello_pi
readelf -h hello_pi
readelf -l hello_pi
```

The resulting executable should identify as an ELF 64-bit AArch64 binary.

## Clean Build Artifacts

```bash
make SRC=hello_pi.c TARGET=hello_pi clean
```


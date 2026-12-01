# Getting Started

Build from a Linux shell with GNU Make, AVR-GCC, AVR binutils and avr-libc. The automated simulator harness also needs a native C compiler, libc development files, pkg-config, libelf development files, simavr headers and library, and GNU `timeout`.

## Toolchain setup

Fedora package names match the toolchain used for this Wiki. The Ubuntu 24.04 command follows the repository's CI recipe. The package installation was not rerun on Ubuntu for this Wiki.

```sh
# Fedora
sudo dnf install git make avr-gcc avr-binutils avr-libc gcc glibc-devel \
    pkgconf-pkg-config elfutils-libelf-devel coreutils curl tar

# Ubuntu 24.04
sudo apt-get update
sudo apt-get install avr-libc binutils-avr ca-certificates curl gcc gcc-avr \
    git libc6-dev libelf-dev make pkg-config coreutils tar
```

Use simavr v1.8 for the test baseline. The build below uses the exact revision in CI and installs to a user-writable directory. Set these environment variables in the shell used for testing. [CI workflow](https://github.com/mustafanz/MicroRT/blob/v0.1.0/.github/workflows/ci.yml)

```sh
rev=f44723e8c42431136d5b4de81f789ded56d7e8fa
work=$(mktemp -d)
prefix="$work/install"
curl -fL "https://codeload.github.com/buserror/simavr/tar.gz/$rev" -o "$work/simavr.tar.gz"
tar -xzf "$work/simavr.tar.gz" -C "$work"
make -C "$work/simavr-$rev" install-simavr RELEASE=1 SIMAVR_VERSION=v1.8 DESTDIR="$prefix"
export PATH="$prefix/bin:$PATH"
export PKG_CONFIG_PATH="$prefix/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
export LD_LIBRARY_PATH="$prefix/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
pkg-config --modversion simavr
```

## Build and run

```sh
git clone --branch v0.1.0 https://github.com/mustafanz/MicroRT.git
cd MicroRT
make
make examples
make test-examples
make test
make size
make disasm
```

| Output | Use |
| --- | --- |
| `build/libmicrort.a` | AVR static archive for linking an application |
| `build/blink.elf`, `build/multitasking.elf` | Linked example firmware with debug symbols |
| `build/*-test.elf`, `build/smoke.elf` | AVR verification images |
| `build/kernel-test`, `build/sim-run` | Native host test and simavr harness |
| `build/*.lst` | Source-interleaved disassembly emitted by `make disasm` |

Build and link your own app with the same MCU, clock, task capacity and tick rate as the archive. [Examples](Examples#build-a-standalone-example) provides the command. Set any physical clock source and fuses separately to match `F_CPU`.

For `avr-gcc: command not found`, install the AVR cross-compiler and check `command -v avr-gcc`. For missing simulator headers or libraries, check `pkg-config --cflags --libs simavr` and the runtime library path. For rejected clock configurations, see [Configuration Reference](Configuration-Reference) and [Troubleshooting](Troubleshooting).

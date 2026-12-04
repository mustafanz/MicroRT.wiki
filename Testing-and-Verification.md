# Testing and Verification

Run the full baseline from the source root. Use a separate build directory for each configuration.

```sh
make BUILD=build/verify all examples test size disasm
ASAN_OPTIONS=detect_leaks=0 make BUILD=build/sanitized HOST_CC=clang \
    HOST_SANITIZERS='-fsanitize=address,undefined -fno-sanitize-recover=all -fno-omit-frame-pointer' \
    test-host
```

## Host and compile-time checks

`test-host` builds the same C kernel against a mock port. It asserts setup state, capacity, invalid and overlapping stacks, valid adjacent buffers, scheduling transitions, max delay, rollover, simultaneous deadlines, critical state preservation and semaphore FIFO. It checks kernel decisions without executing AVR instructions.

`test-config` compiles six deliberately invalid configurations and matches the intended diagnostics. Cases cover another MCU, 17 slots, zero tick frequency, inexact division, a period below 2,048 CPU cycles and a period beyond the Timer1 counter.

## AVR fixtures

| Firmware | What it verifies | New default completion cycle |
| --- | --- | ---: |
| `smoke.elf` | AVR startup with initialized and zeroed static data | 88 |
| `context-test.elf` | Separate stacks and locals, task arguments, 128 voluntary round trips, all 32 registers and SREG with assembly probes, timer and software restore paths and test-only stack margin | 233,107 |
| `scheduling-test.elf` | CPU-bound preemption, equal slice counts, delay rollover, idle, task return, nested critical sections and timing | 4,232,500 |
| `semaphore-test.elf` | Fast acquisition, FIFO and direct grant, deferred dispatch, ISR signal while idle | 21,911 |
| `idle-test.elf` | Start with no application tasks and continuing timer ticks | 50,367 |
| `blink.elf`, `multitasking.elf` | GPIO toggle intervals | 16,003,049 and 16,004,275 |

The voluntary probe uses zero for the request-argument registers and checks restored values accordingly. The preemption probe loads a distinct pattern and temporarily makes r1 nonzero. The harness bounds the run by simulated cycles and a wall-clock timeout. [AVR fixtures](https://github.com/mustafanz/MicroRT/tree/v0.1.0/tests/avr)

## Verification record

The Wiki verification ran the default host suite, Clang AddressSanitizer and UndefinedBehaviorSanitizer with leak detection disabled, all six invalid builds, five AVR fixtures, both example GPIO checks, size reporting and disassembly. Simavr was v1.8 and AVR-GCC was 15.3.0. The same AVR fixture and example targets were also run at the alternate settings listed in [Performance and Benchmarks](Performance-and-Benchmarks#timer-and-gpio).

A new single-slot build passed the blink and idle-only checks. The standalone task lifecycle and producer-consumer listings also compiled and linked, and the producer-consumer firmware passed a GPIO interval check. The previous release record documents the upstream baseline and its test environment. [GitHub Actions CI passed for v0.1.0](https://github.com/mustafanz/MicroRT/actions/runs/46714557818). Physical hardware validation remains pending. [Release verification record](https://github.com/mustafanz/MicroRT/blob/v0.1.0/docs/development.md)

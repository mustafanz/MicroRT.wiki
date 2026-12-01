# Memory Model

ATmega328P provides 32 KiB of Flash and 2 KiB of internal SRAM. A linked image's Flash footprint is `text + data`, including initial values copied into SRAM. Its static SRAM footprint is `data + bss`. Static task stack arrays already contribute their full capacity to this total. Runtime depth describes usage inside those arrays. Leave room for startup stack use and any other application runtime memory outside the arrays.

The kernel uses no heap. It reserves a task table with one slot per configured application task plus idle, a 96-byte idle stack, a 32-bit tick, and byte-sized kernel and dispatch state. With the default AVR build, the archive contains 178 bytes of `data + bss`, including the idle stack and 75 bytes for five 15-byte control blocks. Semaphore objects are allocated by the application and occupy three bytes each on this target. Application stack buffers add their full size to static SRAM. [Footprint measurements](Performance-and-Benchmarks#firmware-footprint)

## Stack sizing

Give each task a dedicated static SRAM buffer for the full lifetime of the kernel. The port validates the address range and the kernel checks overlap with registered stacks. Ownership of the backing array and its sizing remain the application's responsibility. The public 80-byte minimum is an acceptance threshold.

Budget the deepest application path plus the port's 35-byte context frame, C scheduler calls on the outgoing stack, and ordinary ISR frames as applicable. An application ISR can also run on the fixed idle stack. Setup uses the startup stack until successful dispatch abandons that continuation.

Use `AVR_CFLAGS=-fstack-usage` to generate C compiler reports and inspect the assembly separately. For a watermark check, prefill a task stack before registration, exercise the firmware and inspect the lowest modified SRAM address in the buffer. This estimates the depth seen in that run. The kernel provides no guard, overflow detection or memory isolation. [Stack frame](AVR-Context-Switching#stack-frame) · [Context test](https://github.com/mustafanz/MicroRT/blob/v0.1.0/tests/avr/context.c)

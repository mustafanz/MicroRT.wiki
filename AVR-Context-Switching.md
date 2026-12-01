# AVR Context Switching

The ATmega328P has 32 eight-bit general-purpose registers, a 16-bit stack pointer (SP) and a two-byte saved program counter (PC). Return addresses and AVR-GCC function pointers use program word addresses. SREG holds the arithmetic flags and the global interrupt enable bit, I. Since Timer1 can interrupt between instructions, the port saves all registers and SREG, including ABI caller-clobbered registers.

In the classic AVR-GCC ABI, r0 is a scratch register and C code expects r1 to contain zero. Assembly can temporarily use nonzero r1, including as the high byte of a multiplication result. The port pushes r1 before clearing it for the scheduler's C call, then restores the original value when resuming the selected task.

## Stack frame

AVR PUSH stores at SP and then decrements it. A function call or interrupt entry supplies the return address before the assembly pushes r0, SREG, r1 and r2 through r31.

```text
Increasing SRAM addresses →
Saved SP     +1       +2 … +30       +31  +32       +33  +34      +35
(next free)  r31      r30 … r2       r1   SREG     r0   PC high  PC low
                                          I = 0
```

The frame occupies 35 bytes. The bootstrap frame has the same layout, with zero in register and SREG slots. Stack initialization writes the low then high byte of the bootstrap function's word address from the top of the buffer downward. The bootstrap reads the selected task's entry and argument from its control block.

## Switch entry

- **Timer1 compare A.** Hardware pushes the interrupted PC and clears I. The vector saves context and passes SP in r25:r24 to `mrt_schedule_tick`.
- **Voluntary request.** The call pushes a return address. The assembly executes `cli`, saves context and reshuffles the incoming ticks in r25:r22 and semaphore pointer in r21:r20. It calls `mrt_schedule_request` with saved SP in r25:r24, ticks in r23:r20 and semaphore pointer in r19:r18.
- **Start.** C supplies the first selected SP directly to `mrt_port_start`. The setup continuation is abandoned.

The C scheduler executes below the saved frame on the outgoing task stack and returns the selected SP in r25:r24. The assembly sets SPH then SPL with interrupts masked, pops r31 down through r1, restores SREG and then restores r0.

## Return path

The assembly chooses the exit using a flag in r0 that identifies the current switch **entry path**. The selected frame can have a different origin. Timer1 entry uses `RETI`, which pops the PC and enables interrupts. Startup and voluntary requests use `SEI; RET`. `RET` pops the PC, and the instruction immediately after `SEI` executes before a pending interrupt can be serviced. Every resumable task continuation expects interrupts enabled on exit. A returning task can reach the termination path with I clear because its continuation is discarded.

Ordinary application ISRs use their compiler-generated prologue and epilogue and share the interrupted task's stack, including when idle runs. Keep application ISRs non-nesting and avoid blocking calls. For compiler and device references see the pinned port guide. [Context assembly](https://github.com/mustafanz/MicroRT/blob/v0.1.0/ports/avr/context.S) · [AVR port C](https://github.com/mustafanz/MicroRT/blob/v0.1.0/ports/avr/port.c) · [AVR ABI and device references](https://github.com/mustafanz/MicroRT/blob/v0.1.0/docs/avr-port.md)

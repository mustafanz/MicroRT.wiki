# Porting Guide

The released port supports ATmega328P only. Other devices require a port and its own verification. The kernel includes `port.h` for interrupt save and restore, enabled-state queries, SRAM range checks, initial stack construction, timer start, idle and the two context transfer entry points. The port calls back into the C scheduler with interrupts masked and uses the returned stack pointer.

1. Check the device's PC width, SP width, stack addressing and function-pointer representation. A three-byte return address changes the synthetic frame and can require special handling for bootstrap addresses and trampolines.
2. Confirm the register file and compiler ABI. Save every register that can be live across asynchronous preemption, plus SREG and relevant extended address state such as RAMPZ or EIND where present. Clear the ABI zero register for calls into C and restore the outgoing task's recorded value on resumption.
3. Confirm the hardware stack byte order and SP semantics for calls and interrupts. Implement both entry paths and verify restoration between frames with different origins.
4. Choose a periodic timer and vector. Recompute exact prescaler and counter limits, address shared prescaler effects, and define peripheral and sleep register ownership.
5. Update the build and hardware-specific tests. Check SRAM bounds, startup, register probes, separate stacks, wrapping delays, priority of interrupt delivery, semaphore signaling, idle behavior and actual timer intervals. Run those checks on the target silicon and record board, clock and voltage.

Use [AVR Context Switching](AVR-Context-Switching) for the existing contract and [Testing and Verification](Testing-and-Verification) for its coverage. [Port interface](https://github.com/mustafanz/MicroRT/blob/v0.1.0/ports/avr/port.h) · [Port implementation](https://github.com/mustafanz/MicroRT/tree/v0.1.0/ports/avr)

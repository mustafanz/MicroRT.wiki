# Glossary

| Term | Meaning in MicroRT |
| --- | --- |
| RTOS | Real-time operating system. MicroRT supplies a small scheduling and synchronization kernel. |
| Task | An independently scheduled execution context with an entry function and a dedicated stack. |
| Scheduler | Kernel policy that chooses which ready task runs next. |
| Context switch | Saving the outgoing CPU state and restoring a selected task's CPU state. |
| ISR | Interrupt service routine, entered by hardware in response to an interrupt. |
| SREG | AVR status register containing arithmetic flags and the global interrupt enable bit. |
| Stack | Downward-growing AVR SRAM used for return addresses, saved registers and function call storage. |
| Stack pointer (SP) | Register pair identifying the current stack position. |
| Tick | One serviced Timer1 compare A interrupt and the associated increment of the kernel counter. |
| Preemption | Timer-driven interruption of a task so the scheduler can dispatch another. |
| Semaphore | Synchronization object holding one token or an ordered queue of waiting tasks. |
| Critical section | Code guarded by temporarily masking interrupts and restoring the prior state afterward. |
| AVR ABI | Compiler conventions for argument and return registers, register preservation and call interoperability. |
| Idle task | Permanent fallback task selected when no application task is ready. |
| Task control block | Kernel record containing saved SP, entry, argument, stack bounds and scheduling state. |

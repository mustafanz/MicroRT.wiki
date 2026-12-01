# Known Limitations

- **Target and validation.** The AVR build supports ATmega328P. Host tests model kernel decisions and simavr models AVR execution and peripherals. Physical operation, electrical behavior, power use and clock accuracy remain unverified.
- **Task lifecycle.** Application tasks register before startup. IDs, slots and reserved stacks persist until reset. There is no dynamic registration, cancellation, suspension or restart.
- **Scheduling.** One round-robin priority class serves every application task. There is no deadline scheduler, tickless mode or elapsed-time catch-up after missed interrupts.
- **Interrupts and peripherals.** Use ordinary non-nesting ISRs. ISRs run on the interrupted stack and can use the interrupt-safe API subset. Timer1 and SMCR belong to the kernel. Leave the shared prescaler and CPU clock stable.
- **Memory.** No isolation, guard bands, automatic watermarks or overflow interception are present. Monitor application stack budget and ISR use, including idle's fixed stack.
- **Synchronization.** Binary semaphore waits are indefinite. There are no counting semaphores, mutexes or priority inheritance. Shared application state and libc calls still need suitable synchronization.

[API context restrictions](API-Reference) · [Timing and Delays](Timing-and-Delays) · [Stack sizing](Memory-Model#stack-sizing)

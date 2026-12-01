# Kernel Architecture

| Component | Responsibility |
| --- | --- |
| `kernel/task.c` | Kernel state, bounded task registration, bootstrap, idle and voluntary requests |
| `kernel/scheduler.c` | Current task, round-robin cursor, tick processing and dispatch |
| `kernel/tick.c`, `kernel/sem.c` | Atomic tick read, interrupt-state guards and binary semaphore queues |
| `ports/avr/port.c`, `context.S`, `port.h` | Initial stack frame, timer, sleep, interrupt control and register exchange |

```mermaid
flowchart TD
    A["Setup or running task"] --> B["Public C API"]
    B --> C["AVR port and context assembly"]
    T["Timer1 compare A"] --> C
    C --> D["C scheduler"]
    D <--> E["Task control blocks and tick counter"]
    D --> F["Selected task stack pointer"]
    F --> C
    B --> S["Semaphore queue or atomic tick access"]
```

Start selects a stack in C before entering the port. At subsequent dispatch points, the port saves the outgoing context, asks the scheduler for a stack pointer and restores the selected frame. Semaphore signals update the ready state under an interrupt mask and leave dispatch to a scheduling point.

The kernel owns a static array of `MRT_MAX_TASKS + 1` task control blocks. Each stores a saved stack pointer, entry function, argument, stack bounds and state. A union holds either a 32-bit wake tick or the ID of the next semaphore waiter. Application stacks and semaphore objects are caller-owned. The kernel provides a dedicated 96-byte idle stack and executes scheduler calls on the outgoing stack.

Idle stays available after all application tasks terminate. It uses AVR Idle sleep in a `cli`, sleep enable, `sei`, sleep, sleep disable loop. The instruction following `sei` executes before pending interrupt service, allowing sleep entry before an interrupt wakes the core. The next kernel dispatch can resume ready application work. [Scheduler](Scheduler) · [AVR Context Switching](AVR-Context-Switching) · [Kernel internals](https://github.com/mustafanz/MicroRT/blob/v0.1.0/kernel/internal.h)

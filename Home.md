<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/mustafanz/MicroRT/assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/mustafanz/MicroRT/assets/logo-light.svg">
    <img src="https://raw.githubusercontent.com/wiki/mustafanz/MicroRT/assets/logo.png" alt="MicroRT microchip logo" width="120" height="120">
  </picture>
  <h1>MicroRT</h1>
  <p>Small core. Real-time control.</p>
</div>

MicroRT is a statically allocated, preemptive real-time kernel for the ATmega328P. Its fixed task table and application-owned stacks keep memory requirements visible at link time. The C scheduler selects a task while a small AVR port manages Timer1, sleep and register context.

The current version is [v0.1.0](https://github.com/mustafanz/MicroRT/releases/tag/v0.1.0). The default build targets a 16 MHz CPU clock, a 1 kHz tick and four application task slots. Host tests and simavr cover the implementation. Physical hardware validation remains open.

The kernel provides round-robin preemption, voluntary yielding, tick delays, task return, binary semaphores with FIFO handoff and ISR signaling, and nested critical sections. An idle task sleeps when every application task is blocked or finished.

## Documentation

- Build and run the firmware with [Getting Started](Getting-Started), [Examples](Examples) and [Troubleshooting](Troubleshooting).
- Understand the kernel with [Kernel Architecture](Kernel-Architecture), [Task Management](Task-Management), [Scheduler](Scheduler), [Timing and Delays](Timing-and-Delays), [Synchronization](Synchronization) and the [Glossary](Glossary).
- Integrate the kernel using the [API Reference](API-Reference), [Configuration Reference](Configuration-Reference), [Memory Model](Memory-Model) and [Known Limitations](Known-Limitations).
- Inspect the port with [AVR Context Switching](AVR-Context-Switching) and the [Porting Guide](Porting-Guide).
- Reproduce results with [Simulation and Debugging](Simulation-and-Debugging), [Testing and Verification](Testing-and-Verification) and [Performance and Benchmarks](Performance-and-Benchmarks).
- See [Contributing](Contributing) and [Roadmap](Roadmap) for project development.

[Source repository](https://github.com/mustafanz/MicroRT) · [Releases](https://github.com/mustafanz/MicroRT/releases) · [Issue tracker](https://github.com/mustafanz/MicroRT/issues)

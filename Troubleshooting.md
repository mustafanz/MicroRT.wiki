# Troubleshooting

| Symptom | Check |
| --- | --- |
| AVR compiler or `avr/io.h` missing | Install the target toolchain and avr-libc. Confirm `avr-gcc` is the cross-compiler and `MCU=atmega328p`. |
| simavr headers or link library missing | Run `pkg-config --cflags --libs simavr`. Add the installation's `lib/pkgconfig` to `PKG_CONFIG_PATH` or supply `SIM_CFLAGS` and `SIM_LIBS`. |
| libsimavr missing when running | Point `LD_LIBRARY_PATH` at the simavr installation's library directory for the test shell. |
| Unsupported or inexact tick diagnostic | Recalculate the exact prescaler division and ensure 32–65,536 timer counts. At 16 MHz, 1 Hz exceeds the timer limit. |
| Registration fails | Check successful init, startup order, distinct static SRAM buffers, 80-byte minimum and available application slots. |
| Delay or wait returns `MRT_ERR_STATE` | Check that the call runs after startup with interrupts enabled and that a semaphore was initialized before use. |
| Wait never returns | Trace the producer or ISR, confirm it signals the same object and check whether repeated signals coalesced before a wait. |
| Unexpected GPIO period | Match simulator and firmware clocks, check the pin, check Timer1 ownership and inspect interrupt masking or pending flags. Fixtures can report different phase or dispatch delays. |
| Missing bounded simulator result | Select the correct harness mode. UART fixtures must emit a verdict and LED fixtures require three transitions per observed pin. Check the cycle budget and minimum fixture slot count. |
| Reset, corrupted locals or erratic dispatch | Inspect stack high-water marks, call depth and ISR stack use. Verify dedicated buffers and review disassembly around SP and SREG restoration. |
| Host sanitizer link failure | Install the selected compiler's sanitizer runtimes or use another compiler with working runtimes, such as the documented Clang command. |

[Toolchain setup](Getting-Started#toolchain-setup) · [Timing constraints](Configuration-Reference#public-macros) · [Simulator commands](Simulation-and-Debugging)

# Configuration Reference

## Public macros

| Macro | Default or fixed value | Accepted values and effect |
| --- | --- | --- |
| `MRT_MAX_TASKS` | `4` | Integer 1–16. Application slots exclusive of idle. Sets table size and the upper bound of each scheduler scan. Make input is `MAX_TASKS`. |
| `MRT_TICK_HZ` | `1000UL` | Header accepts integer 1–4,294,967,295. AVR also requires exact clock division and 32–65,536 Timer1 counts. Sets tick and delay resolution. Make input is `TICK_HZ`. |
| `MRT_MIN_STACK_BYTES` | Fixed at `80u` | Public constant used to reject undersize registration. Size each buffer for its actual workload. |
| `F_CPU` | Make supplies `16000000` | Build-time clock in Hz, with no port-header default. Must be 1–20,000,000 before timer constraints and match the device clock. Electrical limits depend on the device operating conditions. |

The AVR port also requires the ATmega328P device macro, two-byte PC and 16-bit SP macros from the compiler. Use `MCU=atmega328p`. For candidate clock and tick values, verify that `F_CPU % 64 == 0`, `(F_CPU / 64) % MRT_TICK_HZ == 0` and the resulting count lies within the Timer1 bounds. The prescaler and idle stack size are implementation constants. [Configuration header](https://github.com/mustafanz/MicroRT/blob/v0.1.0/include/mrt_config.h) · [Port checks](https://github.com/mustafanz/MicroRT/blob/v0.1.0/ports/avr/port.c)

## Build controls

| Make variables | Default or source |
| --- | --- |
| `MCU`, `F_CPU`, `TICK_HZ`, `MAX_TASKS`, `BUILD` | `atmega328p`, `16000000`, `1000`, `4`, `build` |
| `AVR_CC`, `AVR_AR`, `AVR_SIZE`, `AVR_OBJDUMP` | `avr-gcc`, `avr-ar`, `avr-size`, `avr-objdump` |
| `AVR_CFLAGS`, `AVR_LDFLAGS` | Empty extra C flags and `-Wl,--gc-sections` |
| `HOST_CC`, `HOST_FLAGS`, `HOST_SANITIZERS` | `cc`, `-O2 -g`, empty |
| `PKG_CONFIG`, `SIM_CFLAGS`, `SIM_LIBS` | `pkg-config`, simavr compile flags and link flags from pkg-config |

```sh
make BUILD=build/8mhz F_CPU=8000000 TICK_HZ=500 MAX_TASKS=8 examples
```

Use the matching definitions for separately built application objects. Multitasking needs two application slots, and the full AVR fixture set needs at least three. The build's configuration files track working flag sets and trigger rebuilds when changed. [Makefile](https://github.com/mustafanz/MicroRT/blob/v0.1.0/Makefile)

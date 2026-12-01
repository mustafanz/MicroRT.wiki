# Performance and Benchmarks

## Firmware footprint

Measured in the Wiki verification using AVR-GCC 15.3.0, ATmega328P, 16 MHz, a 1 kHz tick and four application slots. The Makefile uses `-Os -g -ffunction-sections -fdata-sections` and links with `-Wl,--gc-sections`.

| Linked ELF | text | data | bss | Flash | Static SRAM |
| --- | ---: | ---: | ---: | ---: | ---: |
| Blink | 1,716 B | 2 B | 289 B | 1,718 B | 291 B |
| Multitasking | 1,748 B | 12 B | 401 B | 1,760 B | 413 B |

`make size` runs `avr-size -B`. For these images, Flash is `text + data` and static SRAM is `data + bss`. The archive separately sums to 1,719 bytes of `text + data` and 178 bytes of `data + bss` before linking. The linked images include startup code, application code and statically reserved stacks. See [Memory Model](Memory-Model) for runtime depth.

## Timer and GPIO

The libsimavr v1.8 harness records the first 32 intervals between Timer1 compare A pending edges. The acceptance window is four simulated CPU cycles on either side of `F_CPU / TICK_HZ`.

| CPU clock | Tick rate | Slots | Expected cycles | Observed range |
| --- | ---: | ---: | ---: | ---: |
| 16 MHz | 1,000 Hz | 4 | 16,000 | 15,999–16,001 |
| 8 MHz | 500 Hz | 8 | 16,000 | 15,999–16,001 |
| 8.192 MHz | 4,000 Hz | 16 | 2,048 | 2,047–2,049 |
| 4.194304 MHz | 1 Hz | 3 | 4,194,304 | 4,194,303–4,194,305 |

```sh
make test-avr test-examples
make BUILD=build/8mhz F_CPU=8000000 TICK_HZ=500 MAX_TASKS=8 test-avr test-examples
make BUILD=build/fast F_CPU=8192000 TICK_HZ=4000 MAX_TASKS=16 test-avr test-examples
make BUILD=build/longest F_CPU=4194304 TICK_HZ=1 MAX_TASKS=3 test-avr test-examples
```

GPIO mode checks the interval from the second to the third edge, allowing 1,000 cycles of deviation. At defaults PB5 measured 8,000,000 cycles on both images. PB4 measured 4,000,361 cycles in multitasking against a target of 4,000,000. These are modeled compare and pin intervals. Board oscillator error, interrupt latency and context-switch duration require separate measurements.

## Scheduling fairness

The default scheduling fixture confirmed 129 slices per worker for two continuously runnable CPU-bound tasks while a controller requested a 257-tick delay and then waited its round-robin turn. It counts turns by changes in worker identity. The assertion verifies equal turns for that workload. CPU-cycle equality and standalone context-switch overhead were not measured. [Scheduling fixture](https://github.com/mustafanz/MicroRT/blob/v0.1.0/tests/avr/scheduling.c)

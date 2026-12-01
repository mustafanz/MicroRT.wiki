# Simulation and Debugging

## Interactive simulator and GDB

Build the example, then run simavr with the MCU and clock used at compilation. Interrupt the running simulator with Ctrl+C when finished.

```sh
make examples
simavr -m atmega328p -f 16000000 build/blink.elf
```

For debugging, run simavr in one terminal and an AVR-capable GDB in another. Use `gdb-multiarch` only if its build recognizes the AVR architecture. Check with `gdb-multiarch -batch -ex 'set architecture avr'`.

```sh
simavr -m atmega328p -f 16000000 -g build/blink.elf
```

```sh
avr-gdb build/blink.elf
```

```gdb
target remote localhost:1234
break mrt_task_bootstrap
continue
info registers
disassemble mrt_port_switch
```

Use the ELF that is running in the simulator. Step through the switch to see SP change to another task's stack. At the address in the saved SP, the first occupied frame byte is one address higher. See [Stack frame](AVR-Context-Switching#stack-frame).

## Disassembly

```sh
make disasm
avr-objdump -d --disassemble=__vector_11 build/context-test.elf
avr-objdump -d --disassemble=mrt_port_switch build/context-test.elf
avr-objdump -d --disassemble=mrt_port_start build/context-test.elf
```

## Automated UART, GPIO and cycle checks

```sh
make test-avr test-examples
timeout 15s build/sim-run atmega328p 16000000 build/context-test.elf 1016000
timeout 15s build/sim-run atmega328p 16000000 build/scheduling-test.elf 5480000 16000
timeout 15s build/sim-run atmega328p 16000000 build/multitasking.elf 16132000 8000000 4000000
```

The first four harness arguments are MCU, frequency, ELF and simulated cycle limit. With no extra argument, it expects a USART0 verdict. `#` indicates success and `!` followed by a raw byte indicates the failing fixture check. Locate that number in the tested fixture's `CHECK` calls.

One extra argument selects the expected Timer1 interval in CPU cycles while retaining UART verdicts. Two extra arguments select GPIO mode with expected PB5 and PB4 toggle intervals in cycles. A PB4 interval of 0 disables that pin check. The harness observes modeled Timer1 pending interrupts and port B notifications directly, skipping wall-clock sleep. Its results describe simulated cycles. [Harness source](https://github.com/mustafanz/MicroRT/blob/v0.1.0/tests/simulator/run.c) · [Measurement tolerances](Performance-and-Benchmarks#timer-and-gpio)

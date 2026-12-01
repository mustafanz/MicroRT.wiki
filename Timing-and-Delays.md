# Timing and Delays

MicroRT configures Timer1 in CTC mode 4 with OCR1A as TOP and a fixed prescaler of 64. Start enables Timer1 power, stops the timer, clears its control and mask settings, zeros TCNT1, writes OCR1A, clears the compare A flag and enables the compare A interrupt before starting the timer.

```text
timer_clock_hz = F_CPU / 64
counts_per_tick = timer_clock_hz / MRT_TICK_HZ
OCR1A = counts_per_tick - 1
cycles_per_tick = 64 × counts_per_tick
```

Both divisions must be exact integers. The port accepts 32 to 65,536 counts per tick. The lower bound enforces a minimum period of 2,048 CPU cycles. At the default 16 MHz and 1 kHz, OCR1A is 249 and compare requests are 16,000 cycles apart. The application must keep the shared Timer0/Timer1 prescaler running (`GTCCR.TSM` clear), keep Timer1 and its vector dedicated to the kernel and avoid changing the clock or prescaler once it starts.

## Delay semantics

`mrt_delay(0)` yields. A positive request sets a wake tick equal to the current serviced tick plus the requested count. A one-tick delay can expire shortly after the request if a compare is imminent. At the wake tick the task becomes Ready, with actual resumption determined by round-robin order. Repeated relative delays can drift with respect to an external phase.

The 32-bit counter starts at zero and wraps after roughly 49.7 days at 1 kHz. The scheduler evaluates the unsigned difference `now - wake` and makes a task ready when it is at most `INT32_MAX`. That half-range comparison supports delays through `MRT_DELAY_MAX`, including deadlines across zero. `mrt_tick_get()` masks interrupts around the multi-byte read and restores the previous state.

The tick counts serviced interrupts. Several hardware compares can collapse into a single pending flag while interrupts are masked. The kernel has no elapsed-time catch-up, and clock accuracy on a board depends on its clock source and settings. The simulator measured 15,999–16,001 cycles across 32 default Timer1 pending-edge intervals. [Measurement method](Performance-and-Benchmarks#timer-and-gpio) · [Timer setup](https://github.com/mustafanz/MicroRT/blob/v0.1.0/ports/avr/port.c)

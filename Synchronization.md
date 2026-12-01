# Synchronization

A binary semaphore holds at most one token. Declare a zero-initialized `mrt_sem_t` object and initialize it once with 0 or 1 before sharing it. Keep it alive while callers can reach it or wait on it. Its fields contain internal state and task IDs. Initialize and access it through the API.

A wait consumes a stored token immediately, or queues the running task at the tail and blocks indefinitely. Signal removes the oldest waiter, grants the token directly to that waiter and marks it Ready. Another task cannot take that grant. With no waiters, a signal fills the semaphore and additional signals coalesce. FIFO orders grants. The ready tasks still execute according to the round-robin scheduler.

```text
Waiters before signal    A → B → C
Signal                   A becomes Ready with its grant
Waiters after signal     B → C
```

Wait requires enabled interrupts in task context. Signal is safe from an ordinary non-nesting ISR and restores the previous interrupt state. It schedules no immediate switch. An ISR that signals while idle runs can leave the waiter ready until the next tick. Semaphore initialization belongs in setup before publication of the object.

For short shared-state operations, save interrupt state with `mrt_critical_enter()` and restore it with `mrt_critical_exit(state)`. Pair calls in LIFO order within the same execution context. An inner exit keeps interrupts masked when entered under an outer mask. AVR saves and restores SREG. Avoid blocking calls inside a critical section and keep the duration short enough for timing and interrupt latency goals.

For a single-item producer and consumer, use an initially full semaphore for the free slot and an initially empty semaphore for the ready item. The producer waits for the free slot before writing and the consumer signals that slot after reading. This gives backpressure on the producer and prevents overwriting unread data. [Complete example](Examples#single-slot-producer-and-consumer) · [Semaphore implementation](https://github.com/mustafanz/MicroRT/blob/v0.1.0/kernel/sem.c)

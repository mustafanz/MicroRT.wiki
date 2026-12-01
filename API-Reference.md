# API Reference

Include `micrort.h`. In the snippets, `entry` is an application callback, `stack` is its static array and `gate` is a static semaphore. Use [Examples](Examples) for complete programs. [Public header](https://github.com/mustafanz/MicroRT/blob/v0.1.0/include/micrort.h)

| Public type | Definition and use |
| --- | --- |
| `mrt_status_t` | `uint8_t` status result |
| `mrt_task_id_t` | `uint8_t` task ID. `MRT_TASK_IDLE` is 0 and `MRT_TASK_NONE` is `UINT8_MAX`. |
| `mrt_irq_state_t` | `uint8_t` interrupt-state token. Pass it back unchanged. |
| `mrt_tick_t` | `uint32_t` ticks. `MRT_DELAY_MAX` is `INT32_MAX` cast to this type. |
| `mrt_task_fn` | `void (*)(void *arg)` entry callback. Receives the registered pointer and may return. |
| `mrt_sem_t` | `struct mrt_sem` with `volatile uint8_t state` and `mrt_task_id_t head, tail`. Treat fields as implementation state. |

The anonymous status constants are `MRT_OK` (0), `MRT_ERR_ARGUMENT` (1), `MRT_ERR_CAPACITY` (2), `MRT_ERR_STACK` (3) and `MRT_ERR_STATE` (4).

## mrt_init

```c
mrt_status_t mrt_init(void);
```

Call in setup once per reset, before task registration. Initializes idle and changes the kernel to Ready. Returns `MRT_OK` or `MRT_ERR_STATE` on repeat calls.

`if (mrt_init() != MRT_OK) return 1;`

## mrt_start

```c
mrt_status_t mrt_start(void);
```

Call from setup after successful initialization and registration of any application tasks. Selects the first task or idle, starts Timer1, enables interrupts and transfers control permanently. Returns `MRT_ERR_STATE` for a call before initialization or after start, preserving interrupt state on error.

`return mrt_start();`

## mrt_task_create

```c
mrt_status_t mrt_task_create(mrt_task_fn entry, void *arg, uint8_t *stack,
                             uint16_t stack_size, mrt_task_id_t *out_id);
```

Call in setup between init and start. `entry` and `stack` are required. `arg` is passed verbatim, and `stack_size` is the exclusive static buffer length in bytes. Optional `out_id` points to writable storage outside the task stack and is assigned only on success. Registration writes the initial frame and marks the slot Ready. Returns `MRT_OK`, `MRT_ERR_STATE` outside registration, `MRT_ERR_ARGUMENT` for a null required pointer, invalid address range or detected overlap, `MRT_ERR_STACK` below the minimum or `MRT_ERR_CAPACITY` when there is no slot.

`mrt_task_create(entry, 0, stack, sizeof stack, 0);`

## mrt_yield

```c
mrt_status_t mrt_yield(void);
```

From a running task with interrupts enabled, offers dispatch to the next ready task and returns `MRT_OK` upon resumption. May resume the caller immediately. Returns `MRT_ERR_STATE` before start or with interrupts masked.

`(void)mrt_yield();`

## mrt_delay

```c
mrt_status_t mrt_delay(mrt_tick_t ticks);
```

From a running task with interrupts enabled, yields for zero or blocks the task until it is eligible to run at the requested tick deadline. Returns `MRT_OK` when resumed, `MRT_ERR_ARGUMENT` above `MRT_DELAY_MAX`, or `MRT_ERR_STATE` for an otherwise valid request before start or with interrupts masked.

`(void)mrt_delay(10);`

## mrt_tick_get

```c
mrt_tick_t mrt_tick_get(void);
```

Returns the current counter, initially zero, modulo 2³². Briefly masks interrupts to read atomically and restores prior state. Available in setup, task and non-nesting ISR contexts. Has no error result.

`mrt_tick_t now = mrt_tick_get();`

## mrt_task_current

```c
mrt_task_id_t mrt_task_current(void);
```

Reads the current task ID atomically, including idle ID 0. Returns `MRT_TASK_NONE` before dispatch. In an ordinary ISR it reports the interrupted task. Has no error result.

`mrt_task_id_t self = mrt_task_current();`

## mrt_sem_init

```c
mrt_status_t mrt_sem_init(mrt_sem_t *sem, uint8_t initial);
```

Initialize a live, zero-initialized object before sharing it. `initial` is 0 or 1. Sets token state and empties the queue with interrupts masked, then restores prior state. Returns `MRT_OK`, `MRT_ERR_ARGUMENT` for null or invalid initial value, or `MRT_ERR_STATE` for an initialized object. Use during setup.

`mrt_sem_init(&gate, 0);`

## mrt_sem_wait

```c
mrt_status_t mrt_sem_wait(mrt_sem_t *sem);
```

From a running task with interrupts enabled, takes a token or queues the caller and waits indefinitely. Returns `MRT_OK` after acquisition, `MRT_ERR_ARGUMENT` for null or `MRT_ERR_STATE` for an uninitialized object or invalid execution state.

`(void)mrt_sem_wait(&gate);`

## mrt_sem_signal

```c
mrt_status_t mrt_sem_signal(mrt_sem_t *sem);
```

Grants the token to the oldest waiter and marks it Ready, or leaves one token if nobody is waiting. Restores interrupt state and does not dispatch. Safe in setup, task and non-nesting ISR contexts for an initialized object. Returns `MRT_OK`, `MRT_ERR_ARGUMENT` for null, or `MRT_ERR_STATE` for an uninitialized object.

`(void)mrt_sem_signal(&gate);`

## mrt_critical_enter

```c
mrt_irq_state_t mrt_critical_enter(void);
```

Saves the prior state and masks interrupts. Returns a token, with no error result. May be used in setup, task or non-nesting ISR context. Pair with a matching exit in the same context.

`mrt_irq_state_t saved = mrt_critical_enter();`

## mrt_critical_exit

```c
void mrt_critical_exit(mrt_irq_state_t state);
```

Restores the state from the matching enter. Use in the same context in LIFO order, including in a non-nesting ISR. Restoring an enabled state can permit pending interrupt service. Has no return value or token validation.

`mrt_critical_exit(saved);`

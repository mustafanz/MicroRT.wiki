# Task Management

Call `mrt_init()` once in setup. Register each task before `mrt_start()`. Registration assigns consecutive IDs starting at 1. The default capacity is four application tasks, configurable from 1 to 16. Idle has its own slot at ID 0.

A task entry has signature `void entry(void *arg)`. The bootstrap invokes the function with the pointer supplied at registration. The caller manages storage referenced by that pointer. Each task needs an exclusive static SRAM array of at least `MRT_MIN_STACK_BYTES` bytes, with enough room for its deepest calls and interrupt and scheduler frames. Write an optional task ID to storage outside the stack buffer.

This complete program starts one task that runs once, waits, then returns. Build it as described in [Examples](Examples#build-a-standalone-example).

```c
#include "micrort.h"

static uint8_t task_stack[112];

static void run_once(void *arg)
{
    (void)arg;
    (void)mrt_delay(5);
}

int main(void)
{
    mrt_task_id_t id;
    if (mrt_init() != MRT_OK ||
        mrt_task_create(run_once, 0, task_stack, sizeof task_stack, &id) != MRT_OK) {
        return 1;
    }
    return mrt_start();
}
```

A registered task starts Ready and becomes Running when selected. Yield and timer preemption make it Ready again. A positive delay enters Delayed and an empty semaphore wait enters Waiting. The task returns to Ready at its deadline or upon a semaphore grant. Returning from the entry function marks it Terminated and hands control to the scheduler. Its ID, stack reservation and slot persist until reset. See the [state diagram](Scheduler#task-states) and [registration errors](API-Reference#mrt_task_create).

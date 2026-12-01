# Scheduler

The scheduler scans application slots circularly starting after the last dispatched application ID. Startup begins at slot 1. A Ready slot ends the scan. Idle runs if the scan finds none, and choosing idle preserves the application cursor. Per tick, the kernel scans delayed tasks to release due deadlines and scans for the next ready task. Both scans are bounded by `MRT_MAX_TASKS`.

A Timer1 interrupt ends the current slice even when the task makes no kernel calls. Yield, positive delay, blocking semaphore wait and task return also run dispatch. A wait with a stored token consumes it and resumes the caller directly. A signal makes one waiter ready and leaves the current execution in place.

## Scheduling timelines

```text
Both tasks continuously ready:
time →  start          tick 1         tick 2         tick 3
        | A runs       | B runs       | A runs       | B runs

A yields partway through a tick interval:
time →  start    A yields            tick 1         tick 2
        | A runs | B runs             | A runs       | B runs
```

Software dispatch leaves Timer1 phase unchanged, so the next task can receive a partial slice. A yielded task may resume immediately if it is the only ready application task. Round robin gives continuously ready tasks turns in slot order. Instruction counts and wall time per turn can vary with timer phase, ISRs and critical sections. The scheduler has one priority class and no deadline-based dispatch.

## Task states

```mermaid
stateDiagram-v2
    [*] --> Unused
    Unused --> Ready: Register
    Ready --> Running: Dispatch
    Running --> Ready: Tick or yield
    Running --> Delayed: Positive delay
    Running --> Waiting: Empty semaphore
    Delayed --> Ready: Wake tick reached
    Waiting --> Ready: Signal grants token
    Running --> Terminated: Entry returns
```

Registration leads to Ready, dispatch leads to Running, and tick or yield returns the task to Ready. Delay and semaphore wait block until the corresponding wake event. Entry return ends that task permanently. If all application slots are unused, blocked or terminated, idle runs until a dispatch can select application work. [Scheduler source](https://github.com/mustafanz/MicroRT/blob/v0.1.0/kernel/scheduler.c)

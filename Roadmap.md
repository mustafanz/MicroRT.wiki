# Roadmap

The release record leaves physical ATmega328P validation and hosted CI execution open. The directions below describe possible work beyond v0.1.0. The project has published no committed feature schedule.

- Reproduce timer periods, GPIO behavior and idle wakeups on a documented ATmega328P board, including clock and fuse settings.
- Automate a regression matrix around the supported Timer1 count limits and document CI runs.
- Measure switch cost and wake-to-dispatch latency using a controlled workload with separate reporting for software and timer entry paths.
- Explore optional stack usage diagnostics with explicit SRAM and runtime costs.
- Consider a second AVR port after defining its ABI, timer ownership, context frame and device-specific validation plan.

[Implemented capabilities](Home) · [Release verification record](https://github.com/mustafanz/MicroRT/blob/v0.1.0/docs/development.md)

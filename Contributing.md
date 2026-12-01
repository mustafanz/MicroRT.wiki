# Contributing

Keep changes focused. Use C11 for portable kernel code and GNU AVR assembly for register, stack-pointer and interrupt return operations. Keep AVR dependencies under `ports/avr/`. The public interface lives in `include/`, kernel C in `kernel/`, sample applications in `examples/`, and tests in `tests/host/`, `tests/avr/` and `tests/simulator/`. The main repository keeps versioned documentation in `docs/` and CI instructions in `.github/workflows/`.

Run `make all examples test size` before submitting. Inspect `make disasm` for timer or context changes. Include targeted regressions, tool versions and observed results when behavior changes. Identify simulator and hardware results explicitly. Exclude generated binaries, logs and board-local configuration.

For a bug report, include the MicroRT revision, compiler and simulator versions, build variables, minimal reproduction, expected behavior and observed output. If hardware is involved, provide board and clock settings and describe the measurement. Use focused patches with imperative commit subjects and explain why behavior changes where relevant.

For documentation changes, update the contract and examples together, pin source references to a tagged revision, and verify the commands and Wiki links. Documentation and code contributions use the MIT license. [Contribution guide](https://github.com/mustafanz/MicroRT/blob/v0.1.0/CONTRIBUTING.md) · [Issue tracker](https://github.com/mustafanz/MicroRT/issues) · [MIT License](https://github.com/mustafanz/MicroRT/blob/v0.1.0/LICENSE)

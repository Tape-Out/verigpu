# verigpu

Hugh Perkins's [VeriGPU](https://github.com/hughperkins/VeriGPU), an open-source GPU aimed at machine learning, taken as a black box.

![maturity](https://img.shields.io/badge/maturity-planned-lightgrey) ![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0%20OR%20MulanPSL--2.0-blue) ![upstream](https://img.shields.io/badge/upstream-MIT-lightgrey)

Part of the [Tape-Out](https://github.com/Tape-Out) IP library, wired up by [`xirang`](https://github.com/Tape-Out/xirang). One submodule, not modified: `third_party/verigpu`.

## What this repository adds

The top is `gpu_die`: one core, the GPU controller that talks to the host, and a global memory controller. Upstream keeps its widths and register count as `$unit`-level parameters in `const.sv`, which `-G` cannot reach, so the only knob is the memory size. The three `mem_*.sv` files differ in `memory_size` alone, and `mem` picks one of them.

Those `$unit` parameters also mean the files must form a single compilation unit (`unit: single`), in the order listed. Several files use a parameter before declaring it; the manifest allows `slang:UsedBeforeDeclared` for that and says so in every receipt.

```console
$ ran test verigpu
$ ran config verigpu -s mem=small
```

## Testing

Upstream's own tests run as tasks at each point of the matrix: every assembly example under `examples/direct` with its output compared line by line against `expected/`, and the float, integer divide and memory unit tests. `run.py` always builds against `mem_large.sv`, so the examples run only when `mem=large`.

Icarus Verilog 12 accepts the use-before-declare; the 14 development snapshot rejects it (`Unable to bind parameter adder_width`).

## Limits

Widths and register count are fixed. Global memory is a register array inside the die, not a memory macro; the `16mb` setting is for simulation only. The instruction set follows RISC-V loosely and departs from it where upstream chose to.

## License

This repository: 任选其一 [MIT](LICENSE-MIT) · [Apache 2.0](LICENSE-APACHE) · [木兰宽松许可证 第2版](LICENSE-MULAN).

`third_party/verigpu` stays under **MIT**; see its licence file.

<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# lib

## Purpose
C++ implementation of the Triton compiler library. Mirrors the structure of `include/triton/`: dialect IR implementations, optimization passes, lowering conversions, code-generation targets, and utility functions. This is where all non-trivial compiler logic lives.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `Analysis/` | Implementations of alias analysis, shared memory allocation, axis info, memory barriers (see `Analysis/AGENTS.md`) |
| `Conversion/` | IR lowering pipelines: Triton→TritonGPU and TritonGPU→LLVM (see `Conversion/AGENTS.md`) |
| `Dialect/` | Dialect operation/type/attribute implementations and optimization pass pipelines (see `Dialect/AGENTS.md`) |
| `Instrumentation/` | Compiler instrumentation passes (for profiling/tracing) (see `Instrumentation/AGENTS.md`) |
| `Target/` | LLVM IR generation from TritonGPU IR (see `Target/AGENTS.md`) |
| `Tools/` | LinearLayout arithmetic, swizzling, and utility implementations (see `Tools/AGENTS.md`) |

## For AI Agents

### Working In This Directory
- Every `.cpp` file has a corresponding header in `include/triton/`.
- Optimization passes are registered in pass pipelines; adding a new pass requires updating both `CMakeLists.txt` and a pass registration header.
- Dialect implementations call `registerXxx()` functions that are referenced from `bin/RegisterTritonDialects.h`.

### Testing Requirements
- MLIR FileCheck tests in `test/` exercise these passes via `triton-opt`.
- C++ unit tests in `unittest/` cover analyses and tools.
- Run `lit test/` after modifying passes.

### Common Patterns
- Pass classes inherit from `mlir::OperationPass<OpType>`.
- `CMakeLists.txt` in each subdirectory uses `add_mlir_library` or `add_triton_library`.

## Dependencies

### Internal
- `include/triton/` — public headers

### External
- LLVM/MLIR libraries

<!-- MANUAL: -->

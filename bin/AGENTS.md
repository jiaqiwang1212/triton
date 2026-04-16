<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# bin

## Purpose
Contains the C++ source for Triton's command-line driver tools. These binaries are built alongside the compiler library and provide standalone entry points for optimization, LSP language-server support, IR reduction, and tensor layout inspection.

## Key Files

| File | Description |
|------|-------------|
| `CMakeLists.txt` | Build rules for all binaries in this directory |
| `RegisterTritonDialects.h` | Header that registers all Triton MLIR dialects for use by tools |
| `triton-opt.cpp` | `triton-opt` — MLIR optimizer for Triton IR; applies passes and prints transformed IR |
| `triton-llvm-opt.cpp` | `triton-llvm-opt` — LLVM IR optimizer; wraps llvm-opt with Triton-specific passes |
| `triton-lsp.cpp` | `triton-lsp` — Language Server Protocol server for Triton `.mlir` files (IDE support) |
| `triton-reduce.cpp` | `triton-reduce` — Test-case reducer for minimizing failing IR inputs |
| `triton-tensor-layout.cpp` | `triton-tensor-layout` — Visualizes/inspects Triton tensor layout encodings |

## For AI Agents

### Working In This Directory
- These are thin `main()` wrappers; all logic lives in `lib/` or LLVM/MLIR libraries.
- `RegisterTritonDialects.h` must be kept in sync when new dialects are added to `include/triton/Dialect/`.
- Binary names match their `.cpp` source file names (minus `.cpp`).

### Testing Requirements
- Binaries are exercised indirectly via FileCheck tests in `test/` using `triton-opt`.
- No standalone unit tests in this directory.

### Common Patterns
- Each tool uses `mlir::MlirOptMain` or equivalent MLIR tool infrastructure.
- Pass registration is handled in `RegisterTritonDialects.h`.

## Dependencies

### Internal
- `include/triton/` — dialect/pass headers
- `lib/` — dialect implementations and pass pipelines

### External
- LLVM/MLIR tool infrastructure (`mlir-opt`, `llvm-opt` patterns)

<!-- MANUAL: -->

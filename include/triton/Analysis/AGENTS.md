<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Analysis

## Purpose
Public headers for Triton's MLIR data-flow analyses. These analyses run as part of the compilation pipeline to determine memory access patterns, shared memory requirements, and synchronization needs — enabling downstream passes to generate correct, efficient GPU code.

## Key Files

| File | Description |
|------|-------------|
| `Alias.h` | Shared memory alias analysis: determines which tensors alias the same allocation |
| `Allocation.h` | Shared memory allocation analysis: computes static scratch-pad sizes and offsets for each operation |
| `AxisInfo.h` | Axis information analysis: tracks contiguity, divisibility, and constancy of tensor dimensions (used by coalescing and vectorization passes) |
| `Membar.h` | Memory barrier analysis: determines where `bar.sync`/`fence` instructions are needed between shared-memory producers and consumers |
| `Utility.h` | Shared utility functions used across analyses |

## For AI Agents

### Working In This Directory
- These are declaration-only headers; implementations are in `lib/Analysis/`.
- `AxisInfo.h` is one of the most important files in the codebase — it feeds the coalescing pass, memory access vectorization, and load/store lowering.
- `Allocation.h` produces per-operation shared-memory allocation that is consumed by `Membar.h` and the LLVM lowering.

### Common Patterns
- Analysis results are stored as MLIR attributes or pass-analysis data structures.
- Pass dependencies: `Allocation` depends on `Alias`; `Membar` depends on `Allocation`.

## Dependencies

### External
- MLIR analysis infrastructure (`mlir::DataFlowAnalysis`, `mlir::CallGraph`)

<!-- MANUAL: -->

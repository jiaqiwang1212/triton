<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# lib/Analysis

## Purpose
Implementations of Triton's MLIR data-flow analyses. These analyses run as compiler passes and annotate the IR with information used by optimization and lowering passes downstream.

## Key Files

| File | Description |
|------|-------------|
| `Alias.cpp` | Shared memory alias analysis implementation |
| `Allocation.cpp` | Shared memory static allocation: assigns scratch-pad offsets to operations needing shared memory |
| `AxisInfo.cpp` | Axis information analysis: infers contiguity/divisibility/constancy of tensor dimensions from the IR |
| `Membar.cpp` | Memory barrier insertion analysis: determines which `bar.sync` fences are required |
| `Utility.cpp` | Shared utility functions for analysis passes |
| `CMakeLists.txt` | Build rules for analysis library |

## For AI Agents

### Working In This Directory
- `AxisInfo.cpp` is one of the largest and most complex files — it handles all tensor ops and propagates symbolic range information. Be careful when modifying.
- Analysis results feed directly into `lib/Conversion/TritonGPUToLLVM/` for correct barrier placement and vectorized memory access.
- Pass ordering matters: `Alias` → `Allocation` → `Membar`.

### Testing Requirements
- FileCheck tests: `test/Analysis/`
- C++ unit tests: `unittest/Analysis/`

### Common Patterns
- Each analysis inherits from `mlir::DataFlowAnalysis` or implements a custom `Pass`.
- Results are stored in `DenseMap` keyed by `mlir::Value`.

## Dependencies

### Internal
- `include/triton/Analysis/` — corresponding headers
- `include/triton/Dialect/` — dialect ops being analyzed

<!-- MANUAL: -->

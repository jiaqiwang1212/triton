<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# lib/Conversion

## Purpose
IR lowering passes that transform Triton's high-level IR down to LLVM IR in two major steps: (1) Triton dialect → TritonGPU dialect (layout assignment), and (2) TritonGPU dialect → LLVM dialect (GPU code generation).

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `TritonToTritonGPU/` | Lowers Triton ops to TritonGPU ops by assigning tensor layout encodings; inserts `convert_layout` ops as needed |
| `TritonGPUToLLVM/` | Lowers TritonGPU ops to LLVM dialect; handles vectorized loads/stores, shared memory, barriers, warp shuffles |
| `TritonGPUToLLVM/DotOpToLLVM/` | Specialized lowering of dot/matmul ops to LLVM (mma, wmma, fma variants) |
| `TritonInstrumentToLLVM/` | Lowers TritonInstrument ops (profiling hooks) to LLVM |

## Key Files

| File | Description |
|------|-------------|
| `CMakeLists.txt` | Build rules |

## For AI Agents

### Working In This Directory
- The `TritonToTritonGPU/` pass is where layout decisions are made — this is performance-critical.
- `TritonGPUToLLVM/` is split into many files, one per op category (load, store, dot, reduce, scan, etc.).
- `DotOpToLLVM/` holds the generic FMA lowering (`FMA.cpp`, `FMADotUtility.cpp`); hardware-specific MMA/WMMA/MFMA lowerings live in `third_party/nvidia/lib/TritonNVIDIAGPUToLLVM/DotOpToLLVM/` and `third_party/amd/lib/TritonAMDGPUToLLVM/DotOpToLLVM/`.
- NVIDIA/AMD-specific lowering patterns live in `third_party/nvidia/lib/` and `third_party/amd/lib/`.

### Testing Requirements
- FileCheck tests: `test/Conversion/`

### Common Patterns
- Lowering patterns use `mlir::ConversionPattern` with `TypeConverter` for type translation.
- Op lowering files follow `FooOpToLLVM.cpp` naming.

## Dependencies

### Internal
- `lib/Analysis/` — analysis results used during lowering
- `include/triton/Conversion/` — headers

<!-- MANUAL: -->

<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# third_party/amd

## Purpose
AMD ROCm GPU backend for Triton. Provides the TritonAMDGPU MLIR dialect for AMD-specific GPU ops, Python backend driver (HIP/ROCm), and AMD-specific compiler transforms and lowering passes.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `backend/` | Python backend: `__init__.py`, `compiler.py` (AMDGPU pipeline), `driver.py` (HIP runtime), `driver.c` (C extension), `include/` (ROCm/HIP headers), `lib/` (compiled driver) |
| `backend/include/hip/` | HIP runtime headers |
| `backend/include/hipblas-common/` | hipBLAS common headers |
| `backend/include/hsa/` | HSA (Heterogeneous System Architecture) headers |
| `backend/include/roctracer/` | ROCm tracing headers |
| `include/Analysis/` | AMD-specific analysis headers |
| `include/Dialect/TritonAMDGPU/` | TritonAMDGPU dialect headers (AMD-specific ops: mfma, wmma, scratch memory) |
| `include/Dialect/TritonAMDGPU/IR/` | TableGen dialect definitions |
| `include/TritonAMDGPUToLLVM/` | Headers for AMD GPU → LLVM conversion passes |
| `include/TritonAMDGPUTransforms/` | Headers for AMD-specific MLIR transform passes |
| `include/Utils/` | Shared utility headers (hipblas types, etc.) |
| `lib/Dialect/TritonAMDGPU/` | TritonAMDGPU dialect implementations |
| `lib/Dialect/TritonAMDGPU/IR/` | Op and type implementations |
| `lib/Dialect/TritonAMDGPU/Utility/` | AMD dialect utility functions |
| `lib/TritonAMDGPUDialectToLLVM/` | TritonAMDGPU → LLVM lowering |
| `lib/TritonAMDGPUToLLVM/` | Full AMD GPU → LLVM conversion pipeline |
| `lib/TritonAMDGPUToLLVM/DotOpToLLVM/` | Dot/matmul lowering for AMD hardware (mfma, wmma) |
| `lib/TritonAMDGPUTransforms/` | AMD-specific optimization passes |
| `python/` | AMD Python examples and tests |
| `python/examples/gluon/` | AMD Gluon examples |
| `python/test/` | AMD-specific Python tests |
| `test/` | AMD MLIR FileCheck tests |
| `test/lib/Analysis/` | AMD analysis test helpers |
| `tools/hip/` | HIP tool utilities |
| `unittest/Conversion/` | AMD conversion unit tests |

## For AI Agents

### Working In This Directory
- `backend/compiler.py` drives AMD compilation: TritonGPU IR → AMDGPU LLVM IR → HSACO.
- `backend/driver.py` wraps HIP runtime for device management, memory, and kernel launch.
- AMD GPU architecture targets: CDNA (MI series), RDNA, gfx1250.
- TritonAMDGPU dialect captures AMD-specific ops like `mfma` (Matrix Fused Multiply-Add) and `wmma`.
- AMD tests live in `test/TritonGPU/amd/` and `test/Conversion/amd/` as well as `test/` here.

### Testing Requirements
- Requires AMD GPU hardware (or ROCm emulation) for end-to-end tests
- FileCheck tests in `test/` subdirectory

### Common Patterns
- `backend/compiler.py` implements `add_stages()` with AMD-specific pass pipeline.
- `lib/TritonAMDGPUTransforms/` contains AMD-specific passes like `AccelerateAMDMatmul`.

## Dependencies

### External
- ROCm/HIP toolkit (hipcc, rocm-llvm)
- roctracer (for profiling)

<!-- MANUAL: -->

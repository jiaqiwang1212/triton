<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# third_party/nvidia

## Purpose
NVIDIA GPU backend for Triton. Provides the NVGPU and NVWS MLIR dialects for NVIDIA-specific GPU operations (Tensor Core matmul, TMA, warp specialization), Python backend driver (CUDA), and Hopper-specific compiler transforms.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `backend/` | Python backend: `__init__.py`, `compiler.py` (PTX/CUBIN pipeline), `driver.py` (CUDA runtime), `driver.c` (C extension) |
| `backend/lib/` | Compiled C extension library for CUDA driver access |
| `hopper/` | Hopper (H100/H200) specific C++ transforms |
| `hopper/include/Transforms/` | Hopper transform pass headers |
| `hopper/lib/Transforms/` | Hopper transform implementations (wgmma, TMA pipelining) |
| `hopper/lib/Transforms/WarpSpecialization/` | Warp specialization pass for Hopper |
| `include/Dialect/NVGPU/` | NVGPU dialect headers: NVIDIA GPU ops (cp.async, mma, wgmma) |
| `include/Dialect/NVGPU/IR/` | NVGPU TableGen dialect definitions |
| `include/Dialect/NVWS/` | NVWS (Nvidia Warp Specialization) dialect headers |
| `include/Dialect/NVWS/IR/` | NVWS op definitions |
| `include/Dialect/NVWS/Transforms/` | NVWS transform pass headers |
| `include/NVGPUToLLVM/` | NVGPU → LLVM lowering headers |
| `include/TritonNVIDIAGPUToLLVM/` | TritonNvidiaGPU → LLVM lowering headers |
| `language/cuda/` | CUDA-specific Triton language extensions (exposed to Python) |
| `lib/Dialect/` | NVGPU/NVWS dialect implementations |
| `lib/NVGPUToLLVM/` | NVGPU → LLVM conversion implementations |
| `lib/TritonNVIDIAGPUToLLVM/` | TritonNvidiaGPU → LLVM conversions |
| `lib/TritonNVIDIAGPUToLLVM/DotOpToLLVM/` | Dot/matmul op lowering for NVIDIA hardware (mma, wgmma) |
| `tools/cuda/` | CUDA tool utilities |
| `unittest/Conversion/` | C++ unit tests for NVIDIA conversion passes |
| `unittest/Conversion/TritonGPUToLLVM/` | TritonGPU→LLVM conversion unit tests |

## For AI Agents

### Working In This Directory
- `backend/compiler.py` drives the NVIDIA compilation pipeline: TritonGPU IR → PTX → CUBIN.
- `backend/driver.py` wraps CUDA runtime APIs for device management, memory, and kernel launch.
- Hopper-specific transforms (`hopper/lib/Transforms/`) require CUDA 12.x and Hopper hardware concepts (TMA, wgmma).
- NVWS dialect handles warp specialization at the IR level for Hopper.
- `language/cuda/` exposes CUDA intrinsics like `__syncthreads`, inline PTX, etc. to Triton kernels.

### Testing Requirements
- Requires NVIDIA GPU hardware for end-to-end tests
- FileCheck tests: `test/TritonNvidiaGPU/`, `test/Hopper/`, `test/NVWS/`

### Common Patterns
- `backend/compiler.py` implements `add_stages()` adding nvidia-specific passes to the pipeline dict.
- NVGPU ops represent PTX/CUDA instrinsics symbolically before final LLVM lowering.

## Dependencies

### External
- CUDA Toolkit (nvcc, ptxas, libcuda)
- CUTLASS (for some matmul implementations)

<!-- MANUAL: -->

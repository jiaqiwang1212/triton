<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# third_party

## Purpose
Backend-specific compiler extensions, profiling infrastructure, and vendored libraries. Each subdirectory is a self-contained plugin that extends the core Triton compiler with hardware-specific dialects, passes, and Python backend drivers.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `amd/` | AMD ROCm backend: TritonAMDGPU dialect, LLVM lowering, HIP driver, Python backend (see `amd/AGENTS.md`) |
| `nvidia/` | NVIDIA CUDA backend: NVGPU/NVWS dialects, PTX/CUBIN emission, CUDA driver, Python backend (see `nvidia/AGENTS.md`) |
| `proton/` | Triton Proton profiler: GPU performance profiling library, Proton dialect, Python API (see `proton/AGENTS.md`) |
| `f2reduce/` | Vendored fast floating-point reduction library |

## For AI Agents

### Working In This Directory
- Backend-specific code belongs here, not in `lib/` or `include/triton/`.
- Each backend (`amd/`, `nvidia/`) has its own `backend/__init__.py` registering it with `triton.backends`.
- The `proton/` profiler is an optional component — it can be disabled at build time.
- `f2reduce/` is a vendored third-party library; do not modify its source.

### Common Patterns
- Backend entry point: `third_party/<vendor>/backend/__init__.py` → `compiler.py` + `driver.py`.
- MLIR dialect extensions follow the same `include/` + `lib/` layout as core Triton.

## Dependencies

### Internal
- `include/triton/` and `lib/` — core compiler infrastructure

### External
- CUDA toolkit (nvidia backend)
- ROCm/HIP toolkit (amd backend)
- CUPTI / roctracer (proton profiler)

<!-- MANUAL: -->

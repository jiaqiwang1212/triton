<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# third_party/proton

## Purpose
Triton Proton — a GPU performance profiling library for Triton kernels. Provides a Proton MLIR dialect for injecting profiling ops into kernel IR, a C++ profiling runtime (CUPTI/roctracer-based), and a Python API for collecting, analyzing, and visualizing kernel performance data.

## Key Files

| File | Description |
|------|-------------|
| `CMakeLists.txt` | Build rules for the Proton library |
| `README.md` | Proton documentation and usage guide |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `common/` | Shared utilities used across Proton components |
| `common/include/TraceDataIO/` | Trace data serialization/deserialization headers |
| `common/lib/TraceDataIO/` | Trace data IO implementations |
| `csrc/` | C++ profiling runtime source |
| `csrc/include/Context/` | Profiling context management headers |
| `csrc/include/Data/` | Performance data structures |
| `csrc/include/Driver/GPU/` | GPU driver abstraction for profiling |
| `csrc/include/Profiler/Cupti/` | NVIDIA CUPTI-based profiler headers |
| `csrc/include/Profiler/Instrumentation/` | Instrumentation-based profiler headers |
| `csrc/include/Profiler/Roctracer/` | AMD roctracer-based profiler headers |
| `csrc/include/Session/` | Profiling session management |
| `csrc/include/Utility/` | Profiling utility headers |
| `csrc/lib/` | C++ profiling runtime implementations |
| `Dialect/` | Proton MLIR dialect (Proton + ProtonGPU) |
| `Dialect/include/Dialect/Proton/IR/` | Proton dialect op definitions |
| `Dialect/include/Dialect/ProtonGPU/IR/` | ProtonGPU dialect definitions |
| `Dialect/include/Dialect/ProtonGPU/Transforms/` | ProtonGPU transform pass headers |
| `Dialect/include/Conversion/ProtonGPUToLLVM/` | ProtonGPU → LLVM conversion headers (shared + vendor-specific variants below) |
| `Dialect/include/Conversion/ProtonGPUToLLVM/ProtonNvidiaGPUToLLVM/` | NVIDIA-specific Proton → LLVM conversion headers |
| `Dialect/include/Conversion/ProtonGPUToLLVM/ProtonAMDGPUToLLVM/` | AMD-specific Proton → LLVM conversion headers |
| `Dialect/include/Conversion/ProtonToProtonGPU/` | Proton → ProtonGPU conversion headers |
| `Dialect/lib/` | Dialect implementations (`Analysis/`, `Dialect/`, `ProtonGPUToLLVM/`, `ProtonToProtonGPU/`) |
| `Dialect/lib/ProtonGPUToLLVM/` | ProtonGPU → LLVM lowering; includes `ProtonNvidiaGPUToLLVM/` and `ProtonAMDGPUToLLVM/` vendor subdirectories |
| `proton/` | Python `proton` package |
| `proton/hooks/` | Python profiling hook implementations |
| `scripts/` | Proton utility scripts |
| `test/` | Proton tests |
| `test/examples/` | Example profiling scripts |
| `test/unittest/` | C++ unit tests |
| `tutorials/` | Proton usage tutorials |
| `tutorials/intra_kernel/` | Intra-kernel profiling tutorials |

## For AI Agents

### Working In This Directory
- Proton is an optional component — it can be enabled/disabled at build time via CMake.
- The Python API (`proton/`) is the user-facing profiling interface: `proton.start()`, `proton.stop()`, `proton.dump()`.
- `Dialect/` adds profiling ops to the kernel IR; `csrc/` provides the device-side runtime.
- Two profiling backends: CUPTI (NVIDIA hardware counters) and roctracer (AMD hardware counters).
- Instrumentation-based profiler injects device-side counter reads directly into the kernel.

### Testing Requirements
- Python tests: `python/test/` (proton tests)
- MLIR tests: `test/Proton/`
- Requires hardware for CUPTI/roctracer tests

## Dependencies

### External
- NVIDIA CUPTI (optional, NVIDIA profiling)
- AMD roctracer (optional, AMD profiling)

<!-- MANUAL: -->

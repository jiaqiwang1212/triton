<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# lib/Dialect

## Purpose
Implementations of Triton's MLIR dialects: operation semantics, type systems, canonicalization patterns, and optimization transformation passes.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `Triton/` | Core Triton dialect implementations (see `Triton/AGENTS.md`) |
| `Triton/IR/` | Op definitions, type impls, canonicalization, verifiers, utility functions |
| `Triton/Transforms/` | Triton-level optimization passes (combine, reorder, etc.) |
| `TritonGPU/` | TritonGPU dialect implementations (see `TritonGPU/AGENTS.md`) |
| `TritonGPU/IR/` | Layout encoding impls, op definitions, attribute logic |
| `TritonGPU/Transforms/` | GPU optimization passes: coalescing, pipelining, dot operand optimization, warp specialization |
| `TritonGPU/Transforms/Pipeliner/` | Software pipelining implementation (async memory pipeline scheduling) |
| `TritonGPU/Transforms/WarpSpecialization/` | Warp specialization pass (NVIDIA Hopper-specific) |
| `Gluon/` | Gluon dialect implementations |
| `Gluon/IR/` | Gluon op and type implementations |
| `Gluon/Transforms/` | Gluon transformation passes |
| `TritonInstrument/` | Instrumentation dialect implementations |
| `TritonInstrument/IR/` | Instrumentation op implementations |
| `TritonInstrument/Transforms/` | Instrumentation insertion passes |
| `TritonNvidiaGPU/` | NVIDIA GPU dialect extensions |
| `TritonNvidiaGPU/IR/` | NVGPU op implementations (wgmma, TMA, etc.) |
| `TritonNvidiaGPU/Transforms/` | NVIDIA-specific optimization passes |

## For AI Agents

### Working In This Directory
- `TritonGPU/Transforms/` contains the most performance-sensitive optimization passes in the compiler.
- `Pipeliner/` implements async multi-stage software pipelining — one of the key performance features.
- `WarpSpecialization/` is specific to NVIDIA Hopper (H100) and implements producer/consumer warp split.
- When adding a new pass, register it in both `CMakeLists.txt` and the pass pipeline in the Python compiler.

### Testing Requirements
- FileCheck tests: `test/TritonGPU/`, `test/Triton/`, `test/Gluon/`
- AMD-specific tests: `test/TritonGPU/amd/`

### Common Patterns
- Passes in `TritonGPU/Transforms/` follow the `createXxxPass()` factory pattern.
- `Pipeliner/` files: `PipelineExpander.cpp`, `MatmulLoopPipeline.cpp`, etc.

## Dependencies

### Internal
- `include/triton/Dialect/` — headers
- `lib/Analysis/` — analyses consumed by transformation passes

<!-- MANUAL: -->

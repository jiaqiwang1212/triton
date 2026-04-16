<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Dialect

## Purpose
MLIR dialect definitions for the Triton compiler IR hierarchy. Each dialect captures a distinct abstraction level or hardware target in the compilation pipeline, from the high-level Triton DSL down to GPU-specific layout-aware operations.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `Triton/` | Core Triton dialect: tensor ops (load, store, dot, reduce, scan, reshape, etc.), the primary user-facing IR (see `Triton/AGENTS.md`) |
| `TritonGPU/` | GPU-aware Triton dialect: layout-encoded tensors, shared memory ops, async copies, warp-level collectives (see `TritonGPU/AGENTS.md`) |
| `Gluon/` | Experimental Gluon dialect: explicit warp-level tiling and data movement primitives (see `Gluon/AGENTS.md`) |
| `TritonInstrument/` | Instrumentation dialect: ops for injecting profiling/tracing hooks into kernels (see `TritonInstrument/AGENTS.md`) |
| `TritonNvidiaGPU/` | NVIDIA-specific GPU dialect extensions: Hopper/Ampere-specific ops like `wgmma`, TMA, warp specialization (see `TritonNvidiaGPU/AGENTS.md`) |

## For AI Agents

### Working In This Directory
- Each dialect has `IR/` (ops, types, attrs defined in `.td` TableGen files) and `Transforms/` (pass headers).
- TableGen `.td` files generate C++ source during build — edit the `.td`, not the generated files.
- The compilation pipeline: Triton → TritonGPU (+ optional NvidiaGPU/AMDGPU extensions) → LLVM IR.

### Common Patterns
- `FooDialect.td` — dialect definition (namespace, ops list)
- `FooOps.td` — operation definitions with operands, results, verifiers
- `FooAttrDefs.td` — encoding attributes (blocked, sliced, dot-operand layouts)
- `FooTypes.td` — custom types

## Dependencies

### External
- MLIR dialect infrastructure

<!-- MANUAL: -->

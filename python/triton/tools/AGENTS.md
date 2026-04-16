<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python/triton/tools

## Purpose
Standalone Triton developer tools: ahead-of-time kernel compilation, binary disassembly, shared-library linking, MXFP numeric utilities, ragged TMA helpers, and tensor descriptor utilities. Also contains the experimental Triton-to-Gluon translator.

## Key Files

| File | Description |
|------|-------------|
| `__init__.py` | Tool exports |
| `compile.py` | Ahead-of-time kernel compilation (`triton.tools.compile`) — compiles a kernel to a `.cubin`/`.hsaco` without launching it |
| `link.py` | Links multiple compiled kernel objects into a single shared library |
| `disasm.py` | Disassembles compiled GPU binaries (PTX/SASS/AMDGPU ISA) |
| `build_extern.py` | Builds extern C function declarations for calling CUDA/HIP library routines from Triton kernels |
| `mxfp.py` | MXFP (microscaling floating point) encode/decode utilities |
| `ragged_tma.py` | Helpers for ragged (variable-length) TMA (Tensor Memory Accelerator) operations on Hopper |
| `tensor_descriptor.py` | TMA tensor descriptor construction and management |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `triton_to_gluon_translater/` | Experimental tool that translates Triton kernels to the Gluon warp-level programming model |

## For AI Agents

### Working In This Directory
- `compile.py` and `link.py` together implement AOT (ahead-of-time) compilation, distinct from the JIT path.
- `mxfp.py` is used by tests and benchmarks for MXFP8/MXFP4 quantized matmul workflows.
- `ragged_tma.py` and `tensor_descriptor.py` are specialized for NVIDIA Hopper hardware.

### Testing Requirements
- `python/test/unit/tools/` for tool unit tests

## Dependencies

### Internal
- `compiler/` — for ahead-of-time compilation
- `runtime/driver.py` — for binary loading

<!-- MANUAL: -->

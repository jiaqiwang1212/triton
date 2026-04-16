<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python/triton

## Purpose
The core `triton` Python package (v3.6.0). Provides the user-facing DSL for writing GPU kernels, the JIT compilation pipeline, runtime infrastructure (autotuner, cache, driver), backend abstraction layer, and utility tools. This is what users import when they write `import triton`.

## Key Files

| File | Description |
|------|-------------|
| `__init__.py` | Package entry point; exports `jit`, `autotune`, `compile`, `language`, `testing`, `tools` and other public symbols |
| `errors.py` | `TritonError` base exception class |
| `testing.py` | Test utilities: `assert_close`, `check_type_supported`, perf helpers |
| `knobs.py` | Global compiler knobs/feature flags (runtime-configurable) |
| `_utils.py` | Internal utility functions |
| `_filecheck.py` | FileCheck integration for Python-level IR testing |
| `_internal_testing.py` | Internal testing helpers (not part of public API) |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `language/` | Triton DSL: tensor operations, math, random, standard library (see `language/AGENTS.md`) |
| `compiler/` | JIT compiler pipeline: AST → Triton IR → TritonGPU IR → LLVM IR → PTX/AMDGPU (see `compiler/AGENTS.md`) |
| `runtime/` | JIT runtime: kernel cache, autotuner, driver abstraction, interpreter (see `runtime/AGENTS.md`) |
| `backends/` | Abstract backend interface for vendor-specific drivers and compilers (see `backends/AGENTS.md`) |
| `tools/` | Standalone tools: kernel compilation CLI, disassembler, linker, mxfp utils (see `tools/AGENTS.md`) |
| `experimental/` | Experimental features including the Gluon warp-level programming model (see `experimental/AGENTS.md`) |
| `_C/` | C extension binding stubs (actual `.so` is built by CMake) |

## For AI Agents

### Working In This Directory
- Public API is defined in `__init__.py` — only add symbols there if they must be public.
- `knobs.py` is the canonical place for runtime feature flags (prefer over env vars in new code).
- `_C/libtriton/` contains the pybind11 bindings to the C++ compiler library; it is generated at build time.
- Version is `3.6.0` — declared in `__init__.py`.

### Testing Requirements
- `uv run pytest python/test/unit/` for unit tests of this package

### Common Patterns
- `@triton.jit` → `JITFunction` wraps the kernel; `@triton.autotune` wraps with `Autotuner`.
- All public functions re-exported from submodules through `__init__.py`.

## Dependencies

### External
- pybind11 C extension (`_C/libtriton`) — compiled from `lib/` and bound in Python

<!-- MANUAL: -->

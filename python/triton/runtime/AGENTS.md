<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python/triton/runtime

## Purpose
The Triton JIT runtime: handles kernel caching, JIT compilation triggering, autotuning, memory allocation, device driver abstraction, and the software interpreter for CPU-only debugging.

## Key Files

| File | Description |
|------|-------------|
| `__init__.py` | Exports `JITFunction`, `KernelInterface`, `autotune`, `Config`, `heuristics`, `reinterpret`, `TensorWrapper`, `OutOfResources`, `InterpreterError`, `MockTensor` |
| `jit.py` | `JITFunction` class: the core `@triton.jit` decorator implementation; manages specialization, compilation triggering, and kernel launch |
| `autotuner.py` | `Autotuner` and `Config`: exhaustive/heuristic tuning over `triton.Config` parameter grids |
| `cache.py` | Persistent on-disk kernel cache (keyed by source hash + compilation options) |
| `driver.py` | Abstract GPU driver interface; instantiated by the active backend |
| `build.py` | Compilation orchestration (invokes `compiler.compile` and links results) |
| `interpreter.py` | Pure-Python Triton interpreter for debugging kernels on CPU without a GPU |
| `_allocation.py` | Custom shared-memory allocator hook (`set_allocator`) |
| `_async_compile.py` | `AsyncCompileMode` and `FutureKernel` for background compilation |
| `errors.py` | `OutOfResources` exception for resource limit violations |

## For AI Agents

### Working In This Directory
- `jit.py` is performance-critical: minimizing Python overhead in the JIT path matters.
- `autotuner.py` runs the kernel multiple times with different `Config` settings — be aware of state mutations.
- `cache.py` keys the cache on a hash of source code + compilation flags; changing the hash scheme invalidates all cached kernels.
- `interpreter.py` must faithfully implement all DSL semantics for CPU debugging — keep it in sync with `language/core.py`.

### Testing Requirements
- `python/test/unit/runtime/` for runtime-specific tests
- Interpreter tested in `python/test/unit/` with `TRITON_INTERPRET=1`

### Common Patterns
- `@triton.jit` creates a `JITFunction`; first call triggers compilation and caches the result.
- `Config(kwargs={"BLOCK_SIZE": 128}, num_warps=4)` is the unit of autotuning.

## Dependencies

### Internal
- `compiler/` — invoked when a cache miss occurs
- `backends/` — provides the GPU driver

### External
- hashlib, pathlib — for cache key computation and on-disk storage

<!-- MANUAL: -->

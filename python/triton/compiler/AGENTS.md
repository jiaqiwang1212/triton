<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python/triton/compiler

## Purpose
The Python-side JIT compilation pipeline. Orchestrates the full compilation flow: Python AST → Triton IR → TritonGPU IR → LLVM IR → GPU binary (PTX or AMDGPU). Delegates to C++ library via `_C/libtriton` and to backend plugins in `backends/`.

## Key Files

| File | Description |
|------|-------------|
| `__init__.py` | Exports `compile`, `CompiledKernel`, `CompilationError` |
| `compiler.py` | Main `compile()` function; orchestrates the pass pipeline, invokes C++ passes via pybind11, and delegates to the active backend |
| `code_generator.py` | Python AST → Triton IR: visits the decorated function's AST and emits MLIR Triton ops via pybind11 |
| `errors.py` | `CompilationError` with source location and IR dump support |
| `make_launcher.py` | Generates the Python-side kernel launcher stub (marshals arguments, calls the compiled binary) |

## For AI Agents

### Working In This Directory
- `code_generator.py` is one of the most complex files — it walks the Python AST and builds Triton IR. Understand it before modifying language semantics.
- `compiler.py` sets up the pass pipeline; the ordering of passes matters greatly for performance.
- New compiler flags should be threaded through `compiler.py`'s `CompileOptions` (or equivalent dataclass).
- The backend's `compiler.py` (`third_party/nvidia/backend/compiler.py` etc.) handles GPU-specific stages.

### Testing Requirements
- Compilation errors tested in `python/test/unit/`
- Full compilation tested via kernel execution in `python/test/`

### Common Patterns
- `compile(fn, **options)` returns a `CompiledKernel` with `.asm` (PTX/LLVM/Triton IR) and `.c_wrapper` launcher.

## Dependencies

### Internal
- `language/` — DSL functions that build IR during tracing
- `_C/libtriton` — pybind11 C++ compiler library
- `backends/` — vendor backend pass pipelines

<!-- MANUAL: -->

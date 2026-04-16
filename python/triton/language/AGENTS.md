<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python/triton/language

## Purpose
The Triton DSL language module — defines all tensor operations, math functions, random number generation, and standard library routines available inside `@triton.jit` kernels. This is what users call as `tl.load(...)`, `tl.dot(...)`, etc.

## Key Files

| File | Description |
|------|-------------|
| `__init__.py` | Exports all public DSL symbols (`load`, `store`, `dot`, `reduce`, `scan`, `sum`, `max`, `where`, `arange`, etc.) |
| `core.py` | Core tensor operations: `load`, `store`, `dot`, `reduce`, `scan`, `reshape`, `broadcast`, `expand_dims`, `view`, `trans`, `cat`, `split`, `make_block_ptr`, `advance`, `atomic_*`, `debug_barrier`, `must_use_result`, and all type/constexpr helpers |
| `semantic.py` | Type inference and semantic rules for all DSL operations; called by `core.py` to validate/infer types |
| `standard.py` | High-level standard library: `cdiv`, `zeros`, `zeros_like`, `full`, `flip`, `sort`, `gather`, `histogram` |
| `math.py` | Math intrinsics: `exp`, `log`, `sin`, `cos`, `sqrt`, `abs`, `floor`, `ceil`, `fma`, `clz`, `popcnt`, etc. |
| `random.py` | Philox random number generation for use inside kernels |
| `target_info.py` | Runtime target-info queries (e.g., `constexpr_target_is_cuda()`) |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `extra/` | Vendor-specific language extensions (CUDA/HIP intrinsics exposed to Python) |

## For AI Agents

### Working In This Directory
- Functions in `core.py` are executed in two modes: (1) tracing mode (compiling), where they build IR, and (2) interpreter mode (debugging), where they execute on tensors.
- `semantic.py` enforces Triton's type rules — if adding a new op, you must add its semantic rule here.
- `standard.py` functions are sugar built on top of `core.py` primitives.
- DSL functions must work inside `@triton.jit` — they are not regular Python functions.

### Testing Requirements
- `python/test/unit/language/` for DSL operation correctness tests

### Common Patterns
- `@builtin` decorator marks DSL primitives in `core.py`.
- Type-checking uses `triton.language.core.constexpr` for compile-time values.

## Dependencies

### Internal
- `compiler/code_generator.py` — consumes the IR built by these functions

<!-- MANUAL: -->

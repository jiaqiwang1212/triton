<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python/triton_kernels

## Purpose
A separate Python sub-package (`triton_kernels`) providing high-performance, production-quality Triton kernel implementations — matmul, attention, topk, compaction, swiglu, and numerics utilities. Each kernel is optimized for modern GPU hardware and includes benchmarks and tests.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `triton_kernels/` | Package source: kernel implementations organized by algorithm |
| `triton_kernels/matmul_ogs_details/` | Optimized general sparse (OGS) matmul details |
| `triton_kernels/matmul_ogs_details/opt_flags_details/` | Matmul optimization flag configurations |
| `triton_kernels/compaction_details/` | Sparse tensor compaction kernel details |
| `triton_kernels/numerics_details/` | Numerical precision utilities: `flexpoint.py` (flex-point) and `mxfp.py` (MXFP entry point) |
| `triton_kernels/numerics_details/mxfp_details/` | MXFP kernel internals: `_downcast_to_mxfp.py`, `_upcast_from_mxfp.py` |
| `triton_kernels/swiglu_details/` | SwiGLU activation kernel details |
| `triton_kernels/tensor_details/` | Tensor format and layout helpers |
| `triton_kernels/tensor_details/bitmatrix_details/` | Bit-packed matrix operations |
| `triton_kernels/tensor_details/layout_details/` | Tensor layout utilities |
| `triton_kernels/topk_details/` | Top-K selection kernel details |
| `bench/` | Kernel benchmarks |
| `tests/` | Kernel correctness tests |
| `tests/test_matmul_details/` | Matmul correctness tests |
| `tests/test_tensor_details/` | Tensor operation correctness tests |

## For AI Agents

### Working In This Directory
- This is a standalone package with its own `pyproject.toml` — install separately from `triton`.
- Kernels are implemented as `@triton.jit` functions; each algorithm has a `*_details/` directory for sub-components.
- Benchmarks in `bench/` compare against PyTorch/cuBLAS/cuSPARSELt baselines.
- Tests in `tests/` use pytest; run with `uv run pytest python/triton_kernels/tests/`.

### Testing Requirements
- `uv run pytest python/triton_kernels/tests/`
- Benchmarks: `uv run python python/triton_kernels/bench/bench_matmul.py`

### Common Patterns
- Each kernel module exports a top-level function (e.g., `matmul(a, b)`) and a `@triton.jit` implementation.
- `*_details/` subdirectories contain the low-level building blocks.

## Dependencies

### External
- PyTorch — baseline comparisons
- triton — the Triton compiler package (this sub-package depends on the main `triton`)

<!-- MANUAL: -->

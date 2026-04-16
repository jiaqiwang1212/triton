<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python

## Purpose
The Python-facing layer of Triton. Contains the `triton` Python package (compiler frontend, JIT runtime, language DSL, backend drivers), pre-built optimized kernel library (`triton_kernels`), the full Python test suite, tutorials, and examples.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `triton/` | Core `triton` Python package — language, compiler, runtime, backends, tools, experimental features (see `triton/AGENTS.md`) |
| `triton_kernels/` | High-performance pre-built Triton kernels (matmul, attention, topk, etc.) with benchmarks and tests (see `triton_kernels/AGENTS.md`) |
| `test/` | Python test suite: unit tests, regression tests, backend-specific tests, microbenchmarks (see `test/AGENTS.md`) |
| `tutorials/` | Executable tutorial scripts (01-vector-add, 02-fused-softmax, …) mirroring `docs/getting-started/tutorials/` |
| `examples/` | Standalone usage examples |
| `src/` | Python source layout helpers (if present) |

## Key Files

| File | Description |
|------|-------------|
| (pyproject.toml at root) | Package metadata lives at project root |

## For AI Agents

### Working In This Directory
- Use `uv run pytest python/test/` from the repo root to run Python tests.
- `triton_kernels/` is a separate sub-package with its own `pyproject.toml`.
- Tutorials are both documentation and CI-tested scripts — keep them runnable.
- The `triton` package exposes its public API through `python/triton/__init__.py`.

### Testing Requirements
- Unit tests: `uv run pytest python/test/unit/`
- Full suite: `uv run pytest python/test/`
- Kernel tests: `uv run pytest python/triton_kernels/tests/`

### Common Patterns
- Kernels use `@triton.jit` decorator.
- Backend-specific tests are gated by `@pytest.mark.cuda` / `@pytest.mark.hip`.

## Dependencies

### External
- PyTorch — used in tests and tutorials for tensor creation and reference implementations
- pytest — test runner

<!-- MANUAL: -->

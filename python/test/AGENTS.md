<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python/test

## Purpose
Python-level test suite for Triton. Covers unit tests for DSL operations, runtime behavior, backend compilation, and regression tests for kernel correctness. Most tests require GPU hardware; some (interpreter mode) run on CPU.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `unit/` | Unit tests for individual components |
| `unit/cuda/` | CUDA-specific unit tests |
| `unit/instrumentation/` | Instrumentation/profiling unit tests |
| `unit/language/` | DSL language operation correctness tests |
| `unit/runtime/` | JIT runtime, cache, autotuner tests |
| `unit/tools/` | Compiler tools unit tests |
| `backend/` | Backend integration tests |
| `gluon/` | Gluon-specific Python tests |
| `kernel_comparison/` | Reference vs Triton kernel comparison tests |
| `microbenchmark/` | Performance microbenchmarks |
| `regression/` | Regression tests for known issues |

## For AI Agents

### Working In This Directory
- Run tests with `uv run pytest python/test/`.
- Use `-k test_name` to run a specific test.
- CUDA tests require `@pytest.mark.cuda` and a CUDA-capable device.
- Interpreter tests use `TRITON_INTERPRET=1` env var (no GPU needed).
- Add new tests in the appropriate subdirectory matching the component being tested.

### Testing Requirements
- Full suite: `uv run pytest python/test/`
- Unit only: `uv run pytest python/test/unit/`
- CPU/interpreter: `TRITON_INTERPRET=1 uv run pytest python/test/unit/language/`

### Common Patterns
- Tests instantiate kernels with `@triton.jit` and compare against PyTorch reference implementations.
- `triton.testing.assert_close(actual, expected, rtol=..., atol=...)` for numerical comparisons.
- `@pytest.mark.parametrize` for testing multiple dtypes/shapes/configs.

## Dependencies

### External
- pytest — test runner
- PyTorch — reference implementations and tensor creation
- CUDA/ROCm toolkit — for hardware tests

<!-- MANUAL: -->

<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# test

## Purpose
MLIR FileCheck regression tests for the Triton compiler's C++ passes, dialects, analyses, and conversions. These tests use `lit` (LLVM Integrated Tester) and `triton-opt` to verify IR transformations are correct without requiring GPU hardware.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `Analysis/` | FileCheck tests for data-flow analyses (axis info, allocation, alias) |
| `Analysis/amd/` | AMD-specific analysis tests |
| `Conversion/` | Tests for Triton→TritonGPU and TritonGPU→LLVM lowering passes |
| `Conversion/amd/` | AMD-specific conversion tests |
| `Gluon/` | Tests for the Gluon dialect and its transforms |
| `Hopper/` | NVIDIA Hopper-specific dialect and optimization tests |
| `Hopper/WarpSpecialization/` | Warp specialization pass tests |
| `include/` | Shared test utility headers |
| `include/Analysis/` | Analysis test helpers |
| `lib/` | Test-only C++ libraries (analysis/dialect/instrumentation helpers) |
| `LLVMIR/` | Tests for LLVM IR emission |
| `NVWS/` | NVIDIA Warp Specialization dialect tests |
| `Proton/` | Proton profiling dialect tests |
| `Proton/amd/` | AMD-specific Proton tests |
| `Proton/nvidia/` | NVIDIA-specific Proton tests |
| `Tools/` | Tests for layout and swizzling tools |
| `Triton/` | Core Triton dialect op/transform tests |
| `TritonGPU/` | TritonGPU dialect and optimization pass tests |
| `TritonGPU/amd/` | AMD-specific TritonGPU tests |
| `TritonGPU/samples/` | Sample IR files for TritonGPU tests |
| `TritonNvidiaGPU/` | TritonNvidiaGPU dialect tests |

## For AI Agents

### Working In This Directory
- Tests use `// RUN: triton-opt %s ...` directives.
- Add a new test by creating a `.mlir` file with `// RUN:` and `// CHECK:` annotations.
- Use `utils/generate-test-checks.py` to auto-generate `CHECK:` lines from actual output.
- Run with: `lit test/` or `lit test/TritonGPU/` for a specific subdirectory.

### Testing Requirements
- Requires `triton-opt` binary on PATH (built from `bin/triton-opt.cpp`).
- Hardware-independent — all tests use the interpreter/static IR; no GPU needed.

### Common Patterns
- `// RUN: triton-opt %s -tritongpu-pipeline | FileCheck %s`
- `// CHECK: %{{.*}} = tt.dot`
- Backend-specific tests live in `amd/` subdirectories alongside generic tests.

## Dependencies

### Internal
- `bin/triton-opt` — the main test runner binary
- `lib/` — the passes being tested

### External
- LLVM `lit` — test runner
- FileCheck — pattern-matching checker

<!-- MANUAL: -->

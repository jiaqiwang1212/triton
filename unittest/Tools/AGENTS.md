<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# unittest/Tools

## Purpose
C++ unit tests for Triton's layout utility infrastructure — the `LinearLayout` class and related swizzling/layout helper functions. These tests verify the mathematical correctness of the GF(2) linear algebra underlying all TritonGPU tensor layout reasoning.

## For AI Agents

### Working In This Directory
- `LinearLayout` tests are exhaustive — they verify composition, inversion, slicing, and broadcast operations.
- If modifying `lib/Tools/` or `include/triton/Tools/LinearLayout.h`, run these tests first.
- Run: `ctest -R Tools` from the CMake build directory.

## Dependencies

### Internal
- `lib/Tools/` — LinearLayout implementation

<!-- MANUAL: -->

<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# unittest/Dialect

## Purpose
C++ unit tests for Triton's MLIR dialect implementations. All current test files live under the `TritonGPU/` subdirectory; there are no direct dialect-level test files at this level.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `TritonGPU/` | The only subdirectory with tests: `DialectTest.cpp`, `DumpLayoutTest.cpp`, `LinearLayoutConversionsTest.cpp`, `SwizzleTest.cpp` — covering layout encoding arithmetic, layout conversion correctness, and swizzling |

## For AI Agents

### Working In This Directory
- `TritonGPU/` tests are especially important when modifying layout encoding logic.
- Run: `ctest -R Dialect` from the CMake build directory.

## Dependencies

### Internal
- `lib/Dialect/` — components under test

<!-- MANUAL: -->

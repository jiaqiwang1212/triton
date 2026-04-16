<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# unittest

## Purpose
C++ unit tests for Triton compiler components — analyses, dialect utilities, and layout tools. Uses GoogleTest and is registered with CTest via the `add_triton_ut` CMake macro defined in `cmake/AddTritonUnitTest.cmake`.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `Analysis/` | Unit tests for axis info, allocation, alias, and membar analyses |
| `Dialect/` | Unit tests for dialect op/type/attribute logic |
| `Dialect/TritonGPU/` | TritonGPU-specific dialect unit tests (layout encoding, linear layout arithmetic) |
| `Tools/` | Unit tests for LinearLayout and swizzling utilities |

## For AI Agents

### Working In This Directory
- Tests use GoogleTest (`TEST`, `EXPECT_EQ`, etc.).
- Register new test files by adding them to the relevant `CMakeLists.txt` using `add_triton_ut`.
- Run via `ctest` from the CMake build directory, or `./build/unittest/Analysis/AnalysisTests` directly.

### Testing Requirements
- Requires a CMake build (`cmake .. && make`).
- No GPU required — all tests are pure C++ logic.

### Common Patterns
- Test files are named `<Component>Tests.cpp`.
- LinearLayout tests extensively validate encoding arithmetic used in TritonGPU.

## Dependencies

### Internal
- `lib/Analysis/`, `lib/Dialect/`, `lib/Tools/` — components under test

### External
- GoogleTest — test framework

<!-- MANUAL: -->

<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# unittest/Analysis

## Purpose
C++ unit tests for Triton's analysis utilities. Currently minimal: the single `UtilityTest.cpp` (registered as `TestTritonAnalysis` in `CMakeLists.txt`) exercises helper utilities from `lib/Analysis/Utility.cpp`.

## Key Files

| File | Description |
|------|-------------|
| `UtilityTest.cpp` | GoogleTest cases for `lib/Analysis/Utility.cpp` helpers |
| `CMakeLists.txt` | Registers `TestTritonAnalysis` via `add_triton_ut` |

## For AI Agents

### Working In This Directory
- Tests use GoogleTest.
- Build and run: `ctest -R Analysis` from the CMake build directory.
- Additional analyses (AxisInfo, Allocation, Alias, Membar) are exercised indirectly through lit tests under `test/Analysis/`, not here.

## Dependencies

### Internal
- `lib/Analysis/` — components under test

<!-- MANUAL: -->

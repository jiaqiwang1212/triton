<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# cmake

## Purpose
CMake helper modules and version-pinning files for Triton's build system. Controls how LLVM/MLIR is located, how unit tests are registered, and pins the exact LLVM revision used by the build.

## Key Files

| File | Description |
|------|-------------|
| `AddTritonUnitTest.cmake` | CMake macro `add_triton_ut` to register C++ unit tests under CTest |
| `FindLLVM.cmake` | Custom LLVM discovery module; handles both prebuilt and source-built LLVM |
| `llvm-hash.txt` | Git SHA of the pinned LLVM revision used by this Triton version |
| `json-version.txt` | JSON-encoded version metadata for the LLVM build |
| `nvidia-toolchain-version.json` | Pinned NVIDIA toolchain (CUDA, ptxas) version requirements |

## For AI Agents

### Working In This Directory
- **Never** manually edit `llvm-hash.txt` or `json-version.txt` — these are managed by the release process.
- `FindLLVM.cmake` is consulted before CMake's built-in LLVM finder; patches here affect the entire build.
- `AddTritonUnitTest.cmake` is included by `unittest/CMakeLists.txt`.

### Testing Requirements
- No direct tests; changes here break or fix the entire CMake configure step.
- After edits, run `cmake ..` in the build directory to verify configure succeeds.

### Common Patterns
- Unit tests are registered with `add_triton_ut(TestName SRCS src.cpp LIBS lib1 lib2)`.

## Dependencies

### External
- CMake ≥3.18
- LLVM/MLIR (version pinned in `llvm-hash.txt`)

<!-- MANUAL: -->

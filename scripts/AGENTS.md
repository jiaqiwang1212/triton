<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# scripts

## Purpose
Developer utility scripts for building Triton's dependencies from source.

## Key Files

| File | Description |
|------|-------------|
| `build-llvm-project.sh` | Shell script to clone, configure, and build LLVM/MLIR from source using the pinned hash in `cmake/llvm-hash.txt` |

## For AI Agents

### Working In This Directory
- The `build-llvm-project.sh` script is invoked by `make dev-install-llvm` from the root `Makefile`.
- It reads the LLVM hash from `cmake/llvm-hash.txt` to ensure a reproducible build.
- Output is a built LLVM installation referenced by CMake's `-DLLVM_DIR`.

### Testing Requirements
- No automated tests; validate by running the script and confirming `triton-opt --help` works.

## Dependencies

### Internal
- `cmake/llvm-hash.txt` — provides the LLVM revision to build

### External
- git, cmake, ninja (or make), C++ compiler toolchain

<!-- MANUAL: -->
